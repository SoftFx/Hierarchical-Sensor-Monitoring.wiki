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
Root CA certificate is now created, you just need to install it as a Trusted Root Certificate Authority (for example, you can doubleclick on your ca.crt file and follow the instructions).


## Creating Server Certificate
1. Start from creating private key (you can use 2048 to make the key shorter):
```
openssl genrsa -out server.key 4096
```
2. Next step is generating the signing request:
```
openssl req -new -key server.key -out server.csr
```
You will be asked questions, as when creating CA, you can use configuration file, which also allows to specify some important parameters, for example subjectAltName, the example of config file:
```
###############################################
# Remaining options below  should not be edited
###############################################

[ req ]
default_bits = 4096
distinguished_name  = req_distinguished_name
req_extensions     = req_ext

[ req_distinguished_name ]
countryName                  = Country Name (2 letter code)
countryName_default          = RU
stateOrProvinceName          = State or Province Name (full name)
stateOrProvinceName_default  = Russia
localityName                 = Locality Name (eg, city)
localityName_default         = Irkutsk
organizationName             = Organization Name (eg, company)
organizationName_default     = Example, Co.
commonName                   = Common Name (eg, YOUR name or FQDN)
commonName_max               = 64

[ req_ext ]
basicConstraints = CA:FALSE
keyUsage = nonRepudiation, digitalSignature, keyEncipherment

###############################################
# Edit this line to set subjectAltName contents
###############################################
subjectAltName          = DNS:example.com, DNS:www.example.com, DNS:example.net
```
If you use configuration file, the command should be the following (the configuration file will have name openssl-csr.cnf in the below examples):
```
openssl req -new -key server.key -config openssl-csr.cnf -reqexts req_ext -out server.csr
```

3. Final step is signing your request with certificate authority:
```
openssl ca -cert ca.crt -keyfile ca.key -in server.csr -out server.crt
```
Or, if you used configuration file, you can rather use the following command:
```
openssl x509 -req -days 365  -CA ca.crt -CAkey ca.key -set_serial 01 -extfile openssl-csr.cnf -extensions req_ext -in server.csr -out server.crt
```
HSM server requires .pfx certificate file, which is just another way of storing certificates and having both private and public keys in the same file. To create the file, follow the instructions [How to make .pfx certificate file](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Certificates#how-to-make-pfx).
## Creating Client Certificate

Creating client certificate requires almost same steps:
1. Start from creating private key (you can use 2048 to make the key shorter):
```
openssl genrsa -out client.key 4096
```
2. Next step is generating the signing request:
```
openssl req -new -key client.key -out client.csr
```
3. The you just need to sign your certificate with CA:
```
openssl x509 -sha256 -req -in client.csr -out client.crt -CA ca.crt -CAkey ca.key -CAcreateserial -days 1095
```
That is it: you can use certificate file (the one with .crt extension) to place it in Certificates folder in HSM server folder, but you need to create .pfx file to use it in client app. You can simply go to [How to make .pfx file](https://github.com/SoftFx/Hierarchical-Sensor-Monitoring/wiki/Certificates#how-to-make-pfx).

## How to make pfx
Use this to create a .pfx file from existing .key and .crt files:
```
openssl pkcs12 -export -out certificate.pfx -inkey certificate.key -in certificate.crt
```
If you also have a CA and or (and) an intermediate certificate, use this command:
```
openssl pkcs12 -export -out certificate.pfx -inkey certificate.key -in certificate.crt -in intermediate.crt -in ca.crt
```