# Welcome to the Hierarchical-Sensor-Monitoring wiki!


**Hierarchical Sensor Monitoring (HSM)** - freeware product designed to monitor network usage, sensors (standard and custom), collecting information about the system and drawing up reports. Works in the family of Windows and Linux operating systems.

**Program features:**
* collection of information about data streams passing through specific devices, saving it in the program database;
* data collection via GRPC, https protocols;
* viewing statistics in the database in the form of graphs and tables;
* statistics of transmitted data packets and ping time;
* viewing results in real time or for a certain period of time in the past on different devices;
* collection of data on the load on the memory subsystems and the processor.

The results can be displayed through the program's own graphical interface or in an Internet browser. In addition, a web server is integrated into the program, which allows you to receive data using a remote connection, and the built-in authentication system allows you to monitor the results in multi-user mode. Demonstrating the capabilities of HSM is quite simple. 

Let's consider the operation of the HSM server using the example of connecting the receipt and rendering of the weather chart in the current user location. Below is the current temperature graph:

![image](https://user-images.githubusercontent.com/43994777/229767254-e9cfb412-ebbe-42f9-8ebe-4924c75243ca.png)


In order to deploy the server, we need [docker](https://www.docker.com/). Once installed, you need to run it.

![image](https://user-images.githubusercontent.com/43994777/229570143-02fe1f8a-768b-4dc1-9622-1a4a2cde8a94.png)

Downloading and launching Image is possible manually or through ready-made scripts provided by HSM.

## Manually Install

1. Open [HSM product dockerhub](https://hub.docker.com/r/hsmonitoring/hierarchical_sensor_monitoring/tags);
2. Copy pull command for last image Tag;
3. Open Command prompt;
4. Paste pull command from clipboard;
5. Use "docker images" command ;
6. Use "docker run -d -it -v  C:\HSM\Logs:\app\Logs -v C:\HSM\Config:\app\Config -v C:\HSM\Databases:\app\Databases -p 44330:44330 -p 443:44333 image_ID". Where image_ID - data from step 5.

![image](https://user-images.githubusercontent.com/43994777/229819579-e7ea8b18-0b5f-4b38-adfc-8e89fdc80525.png)

## Scripts Install

On first launch, Docker will prompt you to create a test container. We will use a [special script](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/tree/master/docker_scripts) to quickly set the settings for the HSM server container. It's are two files:

* server_load - download image and start container.
* server_startup - start or restarts a container.

For the first launch of HSM and adding an Image - you need to run the script **server_load.ps1** + the required version of the server (at the moment the latest is 3.16.2, you can see the versions here).


![image](https://user-images.githubusercontent.com/43994777/229749412-dd668228-2fa3-4482-8784-94ea269b3b5e.png)

Docker will add the Image to the list and create a Container for it.

![image](https://user-images.githubusercontent.com/43994777/229752595-f4681bd9-bf2d-436e-93e4-4671d0f396e7.png)
![image](https://user-images.githubusercontent.com/43994777/229752656-5b3e4785-d7de-425a-a7c6-9a3da9141fe2.png)

## Site
Go to browser address - https://localhost:44333/ .The HSM start page will open

![image](https://user-images.githubusercontent.com/43994777/229754859-aec52bae-cfee-4809-9bf2-f41256d410f5.png)

For testing use the base user - Login: default, password: default.

As a result, access to the site will open. The tree tab will present the site's HSM self-monitoring.

![image](https://user-images.githubusercontent.com/43994777/229755258-48963434-0b28-47c7-ae29-71a68be82aad.png)

### Product creating

Now, in order to add our own sensor, which, for example, will track the weather, we need to create a new product. To do this, go to the Products tab. Enter the name of the product, in the corresponding line, and click the "Add (+)" button. This is how a new product will appear.

![image](https://user-images.githubusercontent.com/43994777/229756239-0371ddb7-4728-4fb5-886d-4eb8d7ee4118.png)

Go to the product settings, to do this, click on its name.

![image](https://user-images.githubusercontent.com/43994777/229756815-a6a98218-b1e7-4b3f-9841-886597dd2b44.png)

To transfer data via API, the user needs to know the project key, which is set when creating the product.

![image](https://user-images.githubusercontent.com/43994777/229757935-8c704fa6-6c92-4df8-bc63-28ad262aec37.png)

## Preparing weather data

This resource was used as a source of [weather data](https://open-meteo.com/en/docs/gfs-api#latitude=53.93&longitude=27.61&hourly=temperature_2m) which allows you to get information about the weather in your current locale for every hour.

Using the data from the source, we will [create a script](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/blob/master/.github/install_manual/weather.ps1) that allows to get the temperature, send it to the HSM and thus track the temperature graph.
```bash
Remove-Variable * -ErrorAction SilentlyContinue; Remove-Module *; $error.Clear();
    
function GetWeatherFromSource {
    param([string]$url = "https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.41&hourly=temperature_2m");    
    $headers = @{"Content-Type" = "application/json" }
    $response = Invoke-RestMethod -Uri $url -Headers $headers -Method Get
    $temperature = $response.hourly | Select-Object -ExpandProperty temperature_2m;
    $timestamps = $response.hourly | Select-Object -ExpandProperty time;
    return $temperature, $timestamps
}

function UploadDataToHSM {
   param([string]$productKey, [string]$address, [string]$path, [string]$time, [double]$value, [int]$status, [string]$comment);
   $headers = @{"key" = $productKey; "Content-Type" = "application/json" }
   $fulladdress = $address + "/api/Sensors/double"
   #$body = @{"path" = $path; "time" = Get-Date -Format "yyyy-MM-ddTHH:mm:ss.fff"; "status" = $status; "comment" = $comment; "value" = $value} | ConvertTo-Json # тело запроса в формате JSON
   $body = @{"path" = $path; "time" = $time; "status" = $status; "comment" = $comment; "value" = $value} | ConvertTo-Json # тело запроса в формате JSON
   $response = Invoke-RestMethod -Uri $fulladdress -Headers $headers -Method Post -Body $body
}

$productKey1 = "product_key"
$address1 = "https://localhost:44333"

$path1 = "Weather In Minsk"
$status1 = 1
$comment1 = "Current weather"

[System.Net.ServicePointManager]::ServerCertificateValidationCallback = {$true}

$data = GetWeatherFromSource "https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.41&hourly=temperature_2m"
$weatherDataLength = $data[0].Length
for ($i = 0; $i -lt $weatherDataLength; $i += 1)
{
   Write-Host "$($i + 1) from $weatherDataLength was uploaded"
   UploadDataToHSM $address1 $path1 $data[1][$i] $data[0][$i] $status1 $comment1
}
```
In order to get the graph, we need to replace only one variable - $productKey1 = "product_key". Instead of "product_key" insert the previously generated product key on the site, on the "Products" tab.

![image](https://user-images.githubusercontent.com/43994777/229767254-e9cfb412-ebbe-42f9-8ebe-4924c75243ca.png)

Now, if we add the launch of this script every hour, the temperature will be updated on the chart, to collect and process the received actual data.










