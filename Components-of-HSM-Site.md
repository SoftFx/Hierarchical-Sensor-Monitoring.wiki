**Product** - a logical group in which a physical computer or a group of computers must be specified. Each product must have a unique name. Each product is assigned a unique key, which is used to send data specific to that particular product. In the client application, the product specifies the root of the tree. Sample product list below:

![NewProjectButton](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/.github/Screens/Components/Components1.PNG)

**Sensor** - an entity that transmits its state to the server. The sensor is identified by its name and path in the product tree. An example list of sensors is below:

![NewProjectButton](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/.github/Screens/Components/Components2.PNG)

**Node** - a subgroup for collecting sensors together that is smaller than a product and is represented by a node in the visual tree. An example node for sensors is below (.module is a node, for sensors Collector version, Service alive, Version
and nodes Collector queue stats, Process dotnet)

![NewProjectButton](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/.github/Screens/Components/Components3.PNG)