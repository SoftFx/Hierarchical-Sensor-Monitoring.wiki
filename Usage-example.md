Demonstrating the capabilities of HSM is quite simple.

In order to deploy the server, we need [docker](https://www.docker.com/). Once installed, you need to run it.

![image](https://user-images.githubusercontent.com/43994777/229570143-02fe1f8a-768b-4dc1-9622-1a4a2cde8a94.png)

On first launch, Docker will prompt you to create a test container. We will use a special script to quickly set the settings for the HSM server container.

To install, you need to open the archive. Inside are two files:

server_load - needed to download and start imadge.
server_startup - raises or restarts a container.

For the first launch of HSM and adding an Image - you need to run the script **server_load.ps1** + the required version of the server (at the moment the latest is 3.16.2, you can see the versions here).


![image](https://user-images.githubusercontent.com/43994777/229749412-dd668228-2fa3-4482-8784-94ea269b3b5e.png)

Docker will add the Image to the list and create a Container for it.

![image](https://user-images.githubusercontent.com/43994777/229752595-f4681bd9-bf2d-436e-93e4-4671d0f396e7.png)
![image](https://user-images.githubusercontent.com/43994777/229752656-5b3e4785-d7de-425a-a7c6-9a3da9141fe2.png)

Go to browser address - https://localhost:44333/ .The HSM start page will open

![image](https://user-images.githubusercontent.com/43994777/229754859-aec52bae-cfee-4809-9bf2-f41256d410f5.png)

For testing use the base user - Login: default, password: default.







