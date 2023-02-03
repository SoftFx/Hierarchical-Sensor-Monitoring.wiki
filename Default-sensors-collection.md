# Windows

## Process
Sensors in this category collect the information about the current process (HSM Server process). PerformanceCounter class is used for Windows. C# Process class is used  for non-Windows operating systems.

### AddProcessCpu
The method creates sensor that collects CPU usage percentage into a bar. For Windows, the PerformanceCounter has the following parameters: CategoryName = 'Process', CounterName = '% Processor Time'. For other systems, the following C# code is used:
```C#
var currentProcess = Process.GetCurrentProcess();
return 100.0 * currentProcess.PrivilegedProcessorTime.TotalMilliseconds / currentProcess.TotalProcessorTime.TotalMilliseconds;
```

Method has the next definition:
```C#
IWindowsCollection AddProcessCpu(BarSensorOptions options = null);
```
Returns IWindowsCollection instance for fluent interface.  
Takes BarSensorOptions instance that contains custom options for sensor. If options is null the default options are using. Default options for this sensor are:
* NodePath = "Process monitoring"
* PostDataPeriod = 15 sec
* BarPeriod = 5 min
* CollectBarPeriod = 5 sec

Example:
```C#
var collectorOptions = new CollectorOptions()
{
    AccessKey = Key,
    ServerAddress = "https://localhost",
};
var dataCollector = new DataCollector(collectorOptions);

dataCollector.Windows.AddProcessCpu();

// or with custom options
var options = new BarSensorOptions()
{
    NodePath = "Service monitoring",
    BarPeriod = TimeSpan.FromMinutes(1),
    CollectBarPeriod = TimeSpan.FromSeconds(10),
};
dataCollector.Windows.AddProcessCpu(options);
```

### AddProcessMemory
### AddProcessThreadCount
### AddProcessMonitoringSensors

## System

### AddTotalCpu
### AddFreeRamMemory
### AddSystemMonitoringSensors

## Disk

### AddFreeDiskSpace
### AddFreeDisksSpace
### AddFreeDiskSpacePrediction
### AddFreeDisksSpacePrediction
### AddDiskMonitoringSensors

## WindowsInfo

### AddWindowsNeedUpdate
### AddWindowsLastUpdate
### AddWindowsLastRestart
### AddWindowsInfoMonitoringSensors

## Other

### AddCollectorAlive

# Unix

## Process

### AddProcessCpu
### AddProcessMemory
### AddProcessThreadCount
### AddProcessMonitoringSensors

## Other

### AddCollectorAlive