The are some sensor types, which have different purpose and basic functionality (not depending on data types). All that sensors will be discussed below.

## Performance sensors

Performance sensors are standard sensors, provided by HSMDataCollector library. They allow to monitor general performance of system or/and the service. Performance sensors are described [here](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Standard-Performance-Sensors).

## Instant value sensor

Instant value sensors have the easiest functionality: the data is sent to server right after the sensor gets it. The data must be of a simple type: bool, int, double, string. The following interface unites the sensors:
```C#
public interface IInstantValueSensor<T>
```

## Last value sensor

The sensor also works with simple data types. The difference is that only the latest added value is sent to the server. You may add value 50 times, so the last 50-th value will be sent, 49 previous values will be lost. The sensor has the following interface:
```C#
public interface ILastValueSensor<T>
```

## Bar sensor

Bar sensors may have only two data types: double and int. The bar sensor collects all the data, passed to it. Once the timer ticks, some statistics are calculated and sent to server. The server does not collect all data arrays, only statistical values. Some extra information about bar sensors is provided [here](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/HSMDataCollector#bar-sensors).

## NoParamsFuncSensor

The sensor accepts two parameters: interval and object of type ```Func<T>```. Once the timer ticks, HSMDataCollector tries to invoke the function and get the result. The result is sent to the server then. Otherwise, the error is sent to the server. You can see some code examples below:

```C#
//Current amount of seconds will be sent 
var secondsSensor = dataCollector.CreateNoParamsFuncSensor<string>("sensors/second", "", () => DateTime.Now.Second);

//The error will be sent to the server
var errorSensor = dataCollector.CreateNoParamsFuncSensor<string>("sensors/Error", "",
                () =>
                {
                    string str = "Hello";
                    throw new Exception("WRONG");
                }, 15000);
```

## ParamsFuncSensor

ParamsFuncSensor is a sophisticated combination of BarSensor and NoParamsFuncSensor. In general, is is represented by the following interface:
```C#
public interface IParamsFuncSensor<T, U>
```
The sensor collects values of type ```U``` into the ```List<U>```. Once the timer ticks, ```Func<List<U>, T>``` is invoked. The invocation result is sent to the server in case it is successful. Otherwise, invocation error is sent.
