HSM server is made to collect data from various sources, https API is the currently supported one. 

## API endpoints

You may use the web api, which is running in port you specify in 'sensorsPort' attribute in [server configuration](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Configuration). There are different ways:
1. Use some advanced software for testing APIs, such as [Postman](https://www.postman.com/). You need to send POST requests and add a header with Content-Type = "application/json".
2. Use any programming language you wish and send the request with the headers from above and a data template from the page [Sensors](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Sensors).
3. You might use the swagger, running on a 'gRPCPort' from [server configuration](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Configuration). This way does not require opening sensors page, because swagger provides good data examples.