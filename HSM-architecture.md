![MainScheme](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/.github/Screens/Architecrute/Arch1.png)
Основные модули:

HSM Server - основной сервис проекта, является конечной точкой для пользовательских данных. Служит для обработки, валидирования и хранения данных;

HSM objects - апи продукта, содержит описание в каком виде должны приходить значения на HSM Server для корректной обработки;

Datacollector - нагет с классами для корректных запросов на сервер и различными реализациями датчиков для компьютера;

Wrapper - обёртка над Datacollector, написанная на С++ для возможности использования в плюсовых проектах.

![MainScheme](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/.github/Screens/Architecrute/Arch4.png)

Server:

HSMServer - веб сервер для приёма данных от клиентов и управлением клиентскими сайтами
HSMServer.Core - библиотека для хранения и пересчёта глобального состояния дерева сенсоров
HSMServer.Core.Monitoring - библиотека для мониторинга HSM сервера
Database:

HSMDatabase - менеджер баз данных, служит фасадом для запрос к бд
HSMDatabase.AccessManager - протокол формата сущностей баз данных, необходим для изоляции реализации бд
HSMDatabase.LevelDB - бинарная база данных NoSQL формата, изолирована от общей сборки и работает через AccessManager 
LevelDB:

EnviromentData - база данных с метаинформацией о структуре хсм (юзеры, продукты, сенсоры, ключи, фильтры, настройки и т.д.)
SensorValues - база данных сенсора облегчённого формата (появилась после Sprint 8)
MonitoringData - база данных старого формата (запись отключена после Sprint 8, чтение отключено после Sprint 12)
![MainScheme](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/.github/Screens/Architecrute/Arch5.png)