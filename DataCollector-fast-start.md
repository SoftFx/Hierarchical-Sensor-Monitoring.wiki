```C#
using HSMDataCollector.Core;

var connectionOptions = new CollectorOptions()
{
    AccessKey = "e6150991-08a8-48dc-8152-0458715a1e3c", //should be changed
    ServerAddress = "https://localhost",
};


var _dataCollector = new DataCollector(connectionOptions);

_dataCollector.Windows.AddSystemMonitoringSensors()
                      .AddProcessMonitoringSensors()
                      .AddCollectorMonitoringSensors();

await _dataCollector.Start();
```