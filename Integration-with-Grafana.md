HSM supports the ability to integrate its data with the Grafana service. Supported data types can be found [here](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Supported-Grafana-datasources).

![image](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/43994777/ac9e139e-1769-4034-971b-b670c2915d87)

In order to connect HSM to Grafana, you need to make the following steps:
1. Preparing Grafana to work with HSM (done once on the server);
2. Creating a data source on Grafana;
3. Preparing HSM to work with Grafana;
4. Data integration (creation of dashboards).
***

## Preparing Grafana to work with HSM

The following steps are required to prepare Grafana for HSM integration:
1. LogIn to you Grafana account;
2. Open "Connection" window by Toggle menu;
![image](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/43994777/1eb1029d-57c8-4fb2-9067-5b6bdc00254d)
3. Find "JSON" in connection data;
![image](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/43994777/76a1046a-7204-4be5-89f7-fc7b73bbc0cd)
4. Install "JSON";
![image](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/43994777/2969f782-d862-460f-99dc-ccad06b64066)

This operation is performed 1 time, during the first integration of systems. This completes the preparation for integration.

***


## Creating a data source on Grafana

1. Click "Data source" by Toggle menu.
2. Click "Add new data source"
3. Choose JSON data source.

![image](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/43994777/a7e8fe66-302d-4e91-b3da-2cded2ee5217)

This is what the page will look like.

![image](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/43994777/8a23c61b-8836-432a-810d-8eb56d396014)

This completes the preparation for integration by Grafana. **Steps 1 to 4 - only need to be done once.** To configure subsequent connections, you must perform steps 5 to 7.





