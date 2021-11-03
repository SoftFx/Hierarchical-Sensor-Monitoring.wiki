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