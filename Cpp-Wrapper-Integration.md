# C++ Wrapper Integration Guide

This page is for a developer embedding the native **HSMCppWrapper** library into a downstream
application (e.g. an aggregator). It orients you in ~10 minutes and points to the authoritative
sources; the exact, versioned details live in the bundle's `MANIFEST.md` and in the repo docs linked
below.

---

## 1. What it is

`HSMCppWrapper.dll` is a **pure-native** (no CLR / .NET) C++ library that sends metrics to an HSM
server over HTTP(S). It replaces the old C++/CLI wrapper — the **public ABI is unchanged**: same
headers, same classes (`hsm_wrapper::DataCollectorProxy`, sensors, alert DSL). Under the hood it now
runs on the native `hsm::collector` core plus libcurl (TLS via schannel).

- Platform: **Windows x64**, MSVC, C++17.
- Transport: libcurl, shipped next to the DLL — no .NET runtime is loaded.
- For existing consumer code this is a **relink, with no source changes**.

---

## 2. What you receive (the bundle)

The prebuilt is published as a **GitHub Release tagged `wrapper-v<version>`**, a single zip. Its layout
mirrors a vendored tree, so it unzips straight over a checkout:

```
HSMCppWrapper-<ver>/
  include/HSMCppWrapper/   public ABI headers        (Option A — relink)
  include/hsm_collector/   native core headers        (for Native() and Option B)
  dll/HSMCppWrapper/x64/{Release,Debug}/   HSMCppWrapper.dll + .pdb + libcurl/zlib runtime
  lib/HSMCppWrapper/x64/{Release,Debug}/   HSMCppWrapper.lib        (Option A)
  lib/hsm_collector/x64/{Release,Debug}/   hsm_collector_core.lib   (Option B)
  MANIFEST.md   ← exact version, source commit, and both consume recipes (A / B)
```

> **`MANIFEST.md` inside the bundle is the source of truth.** It records the exact build commit and
> the step-by-step swap recipe. The exact runtime DLL names (libcurl + zlib) are listed there too —
> they depend on the vcpkg build, so they aren't hard-coded here.

### Where to download

The wrapper is published as **its own GitHub Release** — title **`HSMCppWrapper <ver>`**, tag
**`wrapper-v<ver>`** — which is *separate* from the `HSMServer` / `server-v*` releases on the same page.
Open that release and download the **single asset `HSMCppWrapper-<ver>.zip`**: that one zip *is* the
whole bundle shown above — there is nothing else to grab.

- Filtered list of wrapper releases:
  [releases?q=wrapper-v](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/releases?q=wrapper-v)
- A specific version: `https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/releases/tag/wrapper-v<ver>`

Ignore the many `HSMServer` (`server-v*`) releases — those are the monitoring server, not this library.

---

## 3. Quick start — Option A (relink, recommended)

Keep the `DataCollectorProxy` API and just rebuild against the new DLL:

1. Copy `include/`, `dll/`, `lib/` from the bundle over your vendored folders.
2. Put the runtime DLLs (`libcurl…` + `zlib…`) next to your executable (a PostBuild `xcopy dll/**/*.dll
   → OutDir` usually handles this).
3. **Delete the managed leftovers** from your build output / vendored dll dir — they are no longer
   loaded: `HSMDataCollector.dll`, `HSMSensorDataObjects.dll` (and their `.pdb`).
4. Rebuild. No CLR is loaded anymore. The exported ABI matches (verified with `dumpbin
   /LINKERMEMBER`), so the link resolves with zero source edits.

The full recipe (exactly what to overwrite/delete) rides in the bundle's `MANIFEST.md`.

---

## 4. How to use it (API)

The entry point is `hsm_wrapper::DataCollectorProxy`. Constructor:
`(product_key, address, port, module)` — `product_key` is the product's access key (GUID) on the HSM
server, `port` is the Sensor API port (default **44330**), `module` is the module/node name in the tree.

```cpp
#include "HSMCppWrapper.h"
using namespace hsm_wrapper;

DataCollectorProxy collector("<product-key-guid>", "<hsm-host>", 44330, "<Module>");
collector.Initialize();                      // configuration comes from the constructor (see §5)

collector.InitializeSystemMonitoring();      // ready-made system sensor groups
collector.InitializeProcessMonitoring();
collector.InitializeProductVersion("1.2.3.4");

auto load = collector.CreateDoubleSensor("<Module>/load", "average load");

// Alerts via the fluent DSL:
HSMInstantSensorOptions opts;
opts.alerts.push_back(
    AlertsBuilder::IfValue(HSMAlertOperation::GreaterThan, 100)
        .ThenSendNotification("too high: $value")
        .AndSetSensorError()
        .Build());
auto guarded = collector.CreateIntSensor("<Module>/guarded", opts);

collector.StartAsync();                       // or Start()
load.AddValue(3.14);
guarded.AddValue(150);
// ... work ...
collector.Stop();                             // or StopAsync()
```

> **A full working example exercising every sensor kind** (bool/int/double/string, bar, rate,
> last-value, values-function, file, service-state, `Native()`) is
> [`WrapperSmoke.cpp`](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/src/wrapper/WrapperConsole/WrapperSmoke.cpp).
> It drives exactly the public ABI a consumer uses — use it as the reference.

**Error handling:** any failing call throws (`std::exception`; internally `hsm::collector::Error`).
Wrap initialization / sensor creation in `try/catch`.

**Incremental migration (optional):** `collector.Native()` returns the underlying
`hsm::collector::Collector` on the *same* connection, so new sensors can be written directly against
the native API (`Native().CreateDoubleSensor(...)`) while existing ones keep using the wrapper. Add
`#include "hsm_collector/hsm_collector.hpp"` to use it.

---

## 5. Behavioral notes to know (relink path)

The ABI is unchanged, but a few behaviors follow the native backend rather than the old managed one.
For a consumer that passes the defaults these are mostly no-ops, but so you aren't surprised:

- **Boolean sub-flags of `Initialize*Monitoring(...)` are ignored** — the whole standard group is
  registered; individual sub-sensors can't be toggled off.
- **`InitializeDiskMonitoring(target, …)` ignores `target`** — it is now equivalent to
  `InitializeAllDisksMonitoring` (the default disk set, no per-volume targeting).
- **`Initialize(config_path, write_debug)` is a no-op** — configuration is set via the constructor;
  there is no config file / CLR bootstrap. The call is kept in the ABI but does nothing.
- **`SendFileAsync` is synchronous** — it reads the file on the calling thread (despite the name);
  10 MiB cap, UTF-8 text.
- **Function sensors are int-only** — `CreateNoParamsFuncSensor<T>` / `CreateParamsFuncSensor<T,U>`
  throw at creation unless `T` (and `U`) is `int`.
- **Int-rate and time-in-GC sensors are removed** — rate is double-only; there is no managed GC in a
  native host.

The complete old→native mapping table (with per-method status) is in
[`docs/native-collector-migration.md`](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/docs/native-collector-migration.md)
— the most detailed source on behavior.

---

## 6. Alternative — Option B (native adapter, no wrapper)

You can write directly against native `hsm::collector` and drop `HSMCppWrapper.dll` entirely:

- Headers: `#include "hsm_collector/hsm_collector.hpp"` (RAII C++ API over the C ABI in
  `hsm_collector.h`).
- Link (per config): `hsm_collector_core.lib` + `iphlpapi.lib` + `pdh.lib` + `libcurl.lib` (the import
  lib for the shipped `libcurl.dll`, from vcpkg `curl:x64-windows`).
- Ship the same `libcurl…` + `zlib…` runtime next to your binary.

Upside: the newer surface (enum sensors, lifecycle listeners, `find_package(hsm_collector)`). Downside:
method spellings differ — see the same table in
[`docs/native-collector-migration.md`](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/docs/native-collector-migration.md).
Recipe B is also in the bundle's `MANIFEST.md`.

---

## 7. Building the bundle yourself (optional)

```powershell
vcpkg install curl:x64-windows
cmake -S src/wrapper -B build/wrapper `
  -DCMAKE_TOOLCHAIN_FILE=$env:VCPKG_INSTALLATION_ROOT/scripts/buildsystems/vcpkg.cmake `
  -DVCPKG_TARGET_TRIPLET=x64-windows
cmake --build build/wrapper --config Release
cmake --build build/wrapper --config Debug
pwsh src/wrapper/packaging/pack.ps1 -BuildDir build/wrapper -Version 1.0.0
#  → dist/HSMCppWrapper-1.0.0.zip
```

Build / release instructions:
[`src/wrapper/packaging/README.md`](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/src/wrapper/packaging/README.md).

---

## 8. Versions and updates

- A new prebuild is a tag **`wrapper-v<major>.<minor>.<patch>`** (optional pre-release suffix, e.g.
  `wrapper-v1.0.0-rc1`; `+build` metadata in the tag is **not** accepted). Pushing the tag makes CI
  build both configs, run the ABI smoke, and publish a Release with the zip.
- The wrapper version is **independent** of the server version and of the native core's C ABI
  (`HSM_COLLECTOR_VERSION`). Each bundle's `MANIFEST.md` records the exact source commit.
- To update: download the newest `HSMCppWrapper-<ver>.zip` (from the latest `wrapper-v*` release) and
  repeat the §3 recipe.

---

## 9. Where to look (authoritative sources)

| What | Where |
|---|---|
| Exact swap recipe + build commit | `MANIFEST.md` **inside the bundle** |
| Full working example (whole ABI) | [`WrapperSmoke.cpp`](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/src/wrapper/WrapperConsole/WrapperSmoke.cpp) |
| Behavior / old→native mapping | [`docs/native-collector-migration.md`](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/docs/native-collector-migration.md) |
| Building & releasing the bundle | [`src/wrapper/packaging/README.md`](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/src/wrapper/packaging/README.md) |
| Public headers | [`src/wrapper/include/`](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/tree/master/src/wrapper/include) (umbrella: `HSMCppWrapper.h`) |

If something doesn't link, start, or behaves unexpectedly, the most useful details to report are: the
bundle version (from `MANIFEST.md`), the config (Release/Debug), and the linker error / exception text.
