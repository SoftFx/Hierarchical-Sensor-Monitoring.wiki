Certificates

HSM uses client SSL certificates to authenticate users. Server SSL certificate is also needed for HSM server.

Here is the guide for creating your own Certificate Authority, then creating your server and client certificates, and signing them with your Certificate authority. OpenSSL tool will be used. To install OpenSSL please visit [OpenSSL website](https://www.openssl.org/).

Please note, that HSM server app currently requires .crt files for client certificate public keys to be used in server app, as well as .pfx client certificate file to be used in client desktop app.

## Creating Certificate Authority (CA)
Note: if you have an existing CA and want to use it, you can simply skip this step and go to [Client certificate](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Certificates#creating-client-certificate) or rather [Server certificate](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Certificates#creating-server-certificate).

1. Create CA key:
```
openssl genrsa -out ca.key 2048
```
2. Create CA certificate
```
openssl req -x509 -new -key ca.key -days 10000 -out ca.crt
```
You can pass another number with -days parameter, it just sets the period of the certificate being valid.
3. You will need to answer some questions after typed the previous command, feel free to fill it as you want (HSM app does not rely on any of these parameters).
```
Country Name (2 letter code) [AU]:
State or Province Name (full name) [Some-State]:
Locality Name (eg, city) []:
Organization Name (eg, company) [Internet Widgits Pty Ltd]:
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:
Email Address []:
```
Root CA certificate is now created, you just need to install it as a Trusted Root Certificate Authority.


## Creating Server Certificate

## Creating Client Certificate

