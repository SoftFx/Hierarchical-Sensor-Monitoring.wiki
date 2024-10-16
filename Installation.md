In order to to deploy HSM server, we need to take the following steps:
1. [Install Docker](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Installation#Docker-Install);
2. [Deploy HSM image](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Installation#Docker-HSM-image) (manually or using script);
3. [Go to HSM site](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Installation#HSM-site);

To consider the operation of the HSM server using the example, go to [Demonstration work](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Installation#Demonstration-work).

## Docker Install

In order to deploy the server, we need [docker](https://www.docker.com/). Once installed, you need to run it.

![image](https://user-images.githubusercontent.com/43994777/229570143-02fe1f8a-768b-4dc1-9622-1a4a2cde8a94.png)

## Docker HSM image

Downloading and launching Image is possible manually or through ready-made scripts provided by HSM.

### Using docker compose file

1. Download [docker-compose.yml](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/tree/master/docker-compose.yml)
2. Open Command prompt.
3. Use 
```
docker compose up
```
![image](https://github.com/user-attachments/assets/431e0c6c-79fc-479d-a7e3-f64f06f6b10d)

### Manually deploy

1. Open [HSM product dockerhub](https://hub.docker.com/r/hsmonitoring/hierarchical_sensor_monitoring/tags);
2. Copy pull command for last image Tag;
3. Open Command prompt;
4. Paste pull command from clipboard;
5. Use 
```bash
docker images
``` 
6. Use 
```bash 
docker run -u 0 -d -it -v  C:\HSM\Logs:/app/Logs -v C:\HSM\Config:/app/Config -v C:\HSM\Databases:/app/Databases -v C:\HSM\DatabasesBackups:/app/DatabasesBackups -p 44330:44330 -p 44333:44333 imageID
```  

Where image_ID - data from step 5.

![image](https://user-images.githubusercontent.com/43994777/229819579-e7ea8b18-0b5f-4b38-adfc-8e89fdc80525.png)

### Script deploy

On first launch, Docker will prompt you to create a test container. We will use script:
1) If you have [powershell](https://learn.microsoft.com/en-us/powershell/) installed use [server_load.ps1](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/tree/master/docker_scripts/HSMserver/server_load.ps1) to download image and start HSM server container.
2) If you have bash use [load.sh](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/tree/master/docker_scripts/HSMserver/load.sh)

For the first launch of HSM and adding an Image - you need to run the script **server_load.ps1** or **load.sh**.

**Powershell script example**:

![runScript](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/84241056/0b363034-b30e-4f99-a71f-6d9da5d0b2a4)

Docker will add the Image to the list and create a Container for it.

![DockIMG](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/84241056/55cbfc88-ea2c-451d-8d9e-f7102489f861)
![DockCNTR](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/84241056/0b3b4f1e-69bd-4286-9ed3-a8812c9c01d4)

## HSM site
Go to browser address - https://localhost:44333/ .The HSM start page will open

![Browser](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/84241056/b9cde867-6f3a-4578-9e59-94ec418a8907)

For testing use the base user - Login: **default**, password: **default**.

As a result, access to the site will open. The tree tab will present the site's HSM self-monitoring.

![HSMselfMonitoring](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/84241056/05c03b78-d8e0-48a1-b9e1-0b23c8477d32)

## Demonstration work

Let's consider the operation of the HSM server using the example of connecting the receipt and rendering of the weather chart in the current user location. Below is the current temperature graph:

![image](https://user-images.githubusercontent.com/43994777/229767254-e9cfb412-ebbe-42f9-8ebe-4924c75243ca.png)

Instruction how to add any external products (TickTraderServer, Aggregator, AdminEye) to HSM see in [Products](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Site-structure#products) section.

### Product creating

Now, in order to add our own sensor, which, for example, will track the weather, we need to create a new product. To do this, go to the Products tab. Click link "+Add product". Enter the name of the product, in the corresponding line, and click the "Add" button. This is how a new product will appear.

![AddProd](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/84241056/df04acbf-de80-4f22-b3c6-6056929790d6)

Go to the product settings, to do this, click on its name.
To transfer data via API, the user needs to know the project key, which is set when creating the product.

![ProdKey](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/assets/84241056/20fcf14f-d807-4e57-ae71-88b7a8c2525f)

## Collect and send data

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










