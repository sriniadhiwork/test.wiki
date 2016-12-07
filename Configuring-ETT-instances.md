##Startup
edgeserver: 
  Name services
```
  cd /opt/tomcat7/bin
  sudo ./startup.sh
  cd /opt/direct/DirectDNSServices/DirectDNSServer/bin
  sudo ./DirectDNSServer start
```

jamesserver:
```
  cd /opt/james/bin
  sudo ./james start
```
since this also runs the ccda-validator:
```
  cd /opt/tomcat7/bin
  sudo ./startup.sh
```

direct services:
```
  cd /opt/tomcat7/bin
  sudo ./startup.sh
  cd /opt/direct/DirectDNSServices/DirectDNSServer/bin
  sudo ./DirectDNSServer start
```
  
##Configuring the instances to point to your domain

You will require three domains: edgedomain, jamesdomain, directdomain.
Please note that in addition to pointing DNS A records for the corresponding domain names to these servers,
since edgedomain and directdomain also run their own name servers (due to the fact that the certificates need to be published in the DNS for direct) - you may have to add glue records for these two domains as well pointing to the corresponding ips. You will also need to update /opt/ttp/application.properties and /opt/ttp/smtptestcases.json to reflect these domain changes.

#### Direct certificate settings for your domain
Pls update /opt/certificates folders: good/aia folders with appropriate keys for your domain.
Also these certs need to be published to the DNS using 

http://edgeserver:8081/config-ui 
credentials: admin/adm1nD1r3ct
You will have to create your domain using the instructions [here](https://github.com/meaningfuluse/mu2/blob/master/transport/direct-hello-world.md)

http://directserver:8081/config-ui 
credentials: admin/adm1nD1r3ct
update the trust anchors and certificates for your second domain.


#### SSL configurations for mutual-TLS for XDS
Pls update /opt/certificates/xdr files: keystore, keystore.p12, key.pem, cert.pem


#### James server configuration
Create users for your domain and populate the mailboxes for IMAP:
addusers.sh and the mailbox contents for the user accounts [here] (https://github.com/siteadmin/ett/tree/resources/installation-resources/james)

#### Optional: SSL configurations for HTTPS 

SSL can be enabled through apache and/or springboot combination.
Pls update /opt/ttp/application.properties, /opt/certificates/private and/or /etc/apache2 conf files.


#### Maintenance notes
1. Please remove /opt/ttp/ccda_objectives.txt to reflect the refresh github resources periodically.
2. 

