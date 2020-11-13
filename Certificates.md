Certificates

HSM uses client SSL certificates to authenticate users. Server SSL certificate is also needed for HSM server.

Here is the guide for creating your own Certificate Authority, then creating your server and client certificates, and signing them with your Certificate authority. OpenSSL tool will be used. To install OpenSSL please visit [OpenSSL website](https://www.openssl.org/).

Please note, that HSM server app currently requires .crt files for client certificate public keys to be used in server app, as well as .pfx client certificate file to be used in client desktop app.

## Creating Certificate Authority (CA)
Note: if you have an existing CA and want to use it, you can simply skip this step and go to [Client certificate](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Certificates#creating-client-certificate) or rather [Server certificate](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Certificates#creating-server-certificate).

## Creating Server Certificate

## Creating Client Certificate

