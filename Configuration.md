HSM server needs some configuration steps to be performed before using it. You need to create server and client certificates to start working. Follow the guide: [Certificates guide](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Certificates). Configuration steps for HSM server are provided first, if you have a working HSM server and need to configure a new client, go to the [Client configuration section](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Configuration#client-configuration).

## Server configuration

Here are the steps to configure HSM server to work properly.
1. Create a folder with name 'Config' in the folder, where HSM server is installed.
2. Create a file with name 'config.xml'
3. Here are the example of the file contents
```
<?xml version="1.0" ?>
<config>
  <serverConfiguration certificate="hsm.server.pfx">
    <endpointsConfiguration gRPCPort="5015" sensorsPort="44330"/>
  </serverConfiguration>
</config>
```
4. Parameter 'certificate', which is in the node 'serverConfiguration', should contain the name of your server certificate file without the path
5. The parameters of the 'endpointsConfiguration' have the following meanings:
*  gRPCPort - the parameter is a port number, which all desktop client apps will be using to connect via gRPC protocol.
* sensorsPort - the port for receiving data, which should be used when send it to the server (Link will be added later)
Server is now configured to work in a data collection mode, follow next steps co configure client connections
6. Create a file with name 'Users.xml'
7. Here are the example of the file contents
```
<?xml version="1.0" ?>
<users>
  <user Name="test" Certificate="test.crt">
    <products>
	  <product Name="Srv-138" />	  
	  <product Name="Server2" />
	  <product Name="TEST" />
	</products>	  
  </user>
</users>
```
7. Add 'user' node for every user you want to be able to connect to the server
* Write username as a 'Name' attribute value
* Write client certificate name for the user in the 'Certificate' attribute.
* IMPORTANT!!! Please note, that every client app must have a unique username and certificate to login, otherwise, sensor updates will be missing!
* Add 'product' node, and put the product name in the 'Name' attribute for every product you want the user to be able to monitor. (The feature is currently disabled).
8. Create a folder named 'Certificates' in the 'Config' folder
9. Put server certificate file, which usually has .pfx extension, to this folder (the name of the certificate should have been written in config.xml file at the step 4.
10. Put client certificates, which usually have .crt extension, to this folder (please notice, that the files must have the names, which were used in 7.2)
Server configuration is now done, you may use the whole product functionality as soon as you configure and start the first client app

## Client configuration

Here are the steps for configuring HSM desktop client properly:
1. Create a folder with name 'Config' in the folder, where you have installed HSM client (if the config folder does not already exist)
2. Create a file named 'Config.xml'.
3. Your config file must be looking similar to this one:
```
<?xml version="1.0" ?>
<config>
	<connection address="https://localhost" port="5015" />
</config>
```
4. Put the address of the HSM server you want to connect in the 'address' attribute, and write the port from 'gRPCPort' in [server configuration](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Configuration#server-configuration) in the 'port' attribute.
5. Return to 'Config' folder and create a folder named 'Certificates'
6. Put your client SSL certificate file, the one which contains both public and private keys, into 'Certificates' folder.
That's it, you have now configured your HSM client and it is ready to start.