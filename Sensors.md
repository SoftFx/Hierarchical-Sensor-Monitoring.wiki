**Sensor** - software tool whose task is to collect, process and provide the information received upon request.

HSM uses two types of sensors:
* **Passive** - collects and broadcasts the information received; 
* **Active** - collects, broadcasts and processes the information received.

When data is sent to the server, two parameters are required. The parameters do not depend on the type of the sensor. The parameters are **Key** and **Path**.

* **Key** - a unique string used to identify the product. Every product has a unique key, which is needed to send the data. Data objects without key will not be stored and passed to clients.

* **Path** - a string of specific format, which shows the path to the sensor inside a tree. A product is a tree root and the sensor is a tree leaf.

**Path** has the following format: "branch1/branch2/branch3/sensor_name". "branch1", "branch2" and "branch3" display the path to the sensor, "sensor_name" is the name of the particular sensor. The string after the last '/' symbol in the path is considered to be the sensor name, if there are no other sensor values with the given name by the given path, a new sensor object is created on the server. Data with incorrect **Path** value is simply ignored.
 
