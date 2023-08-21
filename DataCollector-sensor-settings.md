``` C#
            var collector = new DataCollector(productKey);

            var instantSensorSettings = new InstantSensorOption()
            {
                Description = "tests",
                SensorUnit = Unit.KB,

                KeepHistory = TimeSpan.FromDays(31),
                SelfDestroy = TimeSpan.FromDays(31),

                EnableForGrafana = true,
                AggregateData = true,

                TtlAlert = AlertFactory.IfInactivityPeriodIs(TimeSpan.FromMinutes(15)).ThenSetIcon("🎃").AndNotify("Time is over").Build(),

                Alerts = new List<InstantAlertTemplate>
                {
                    AlertFactory.IfValue(AlertOperation.GreaterThan, 5).ThenNotify("$product $path test").AndSetIcon("🤣").AndSetSensorError().Build(),
                    AlertFactory.IfComment(AlertOperation.IsChanged).ThenNotify("$product $path comment is changed").AndSetIcon("🎃").BuildAndDisable(),

                    AlertFactory.IfValue(AlertOperation.GreaterThan, 5).AndValue(AlertOperation.LessThanOrEqual, 20).ThenSetIcon("Sds").BuildAndDisable(),
                }
            };

            var sensor = collector.CreateDoubleSensor("testSettings/testAlerts22222", instantSensorSettings);

            await collector.Start();
```