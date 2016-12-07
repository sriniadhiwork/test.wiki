
##Configuring the AMI to point to your domain

#### SSL configurations

1. Once you have the the PKCS12 files for enabling SSL, these are the places you have to configure:

/opt/ttp/application.properties - uncomment the following lines and fill in the values
```
#1a.ssl options - comment if ssl not required
#server.ssl.key-store = /opt/ttp/certificates/private/yourdomainkey.p12
#server.ssl.key-store-password =
#server.ssl.keyStoreType = PKCS12
#in case of multipe leys you will need the alias to identify
#server.ssl.keyAlias = tomcat
#server.ssl.ciphers=ECDHE-RSA-AES256-GCM-SHA384,ECDHE_RSA_WITH_AES_256_CBC_SHA384,TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA,TLS_RSA_WITH_AES_256_CBC_SHA256,TLS_RSA_WITH_AES_256_CBC_SHA
#server.ssl.protocol=TLS
```

/etc/apache2/sites-enabled/000-default.conf

```
       #uncomment this for forcing ssl
       #Redirect    301    /     https://ttpedgedev.sitenv.org/ttp/
```


2. 