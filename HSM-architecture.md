![MainScheme](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/.github/Screens/Architecrute/Arch1.png)

Main modules:

* **HSM Server** - the main service of the project, is the end point for user data. Serves for processing, validating and storing data;
* **HSM objects** - api of the product, contains a description in what form the values ​​should come to the HSM Server for correct processing;
* **Datacollector** - nugget with classes for correct requests to the server and various sensor implementations for the computer;
* **Wrapper** - a Datacollector wrapper written in C++ to be used in positive projects.

![MainScheme](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/.github/Screens/Architecrute/Arch4.png)

Server:

* HSMServer - веб сервер для приёма данных от клиентов и управлением клиентскими сайтами
* HSMServer.Core - библиотека для хранения и пересчёта глобального состояния дерева сенсоров
* HSMServer.Core.Monitoring - библиотека для мониторинга HSM сервера

Database:

* HSMDatabase - менеджер баз данных, служит фасадом для запрос к бд
* HSMDatabase.AccessManager - протокол формата сущностей баз данных, необходим для изоляции реализации бд
* HSMDatabase.LevelDB - бинарная база данных NoSQL формата, изолирована от общей сборки и работает через AccessManager 

LevelDB:

* EnviromentData - база данных с метаинформацией о структуре хсм (юзеры, продукты, сенсоры, ключи, фильтры, настройки и т.д.)
* SensorValues - база данных сенсора облегчённого формата (появилась после Sprint 8)
* MonitoringData - база данных старого формата (запись отключена после Sprint 8, чтение отключено после Sprint 12)
![MainScheme](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/.github/Screens/Architecrute/Arch5.png)