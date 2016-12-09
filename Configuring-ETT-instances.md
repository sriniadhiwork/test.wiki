ONC has made the AMIs (Amazon Machine Images) required to enable setting up ETT instances; these are currently available as private images and can be requested from ONC by providing your AWS account id. This document details the steps necessary to configure the instantiated AMIs.

##Configuring the instances to point to your domain

ETT architecture requires three instances and three registered domains for running all the components: we will refer to these three domains as edgedomain, jamesdomain, directdomain. The provided instances are functional with these pre-configured parameters for the above three domains:
ttpedgedev.sitenv.org, ttpdsdev.sitenv.org, ttpds2.sitenv.org. After instantiating you will have to follow the outlined steps to point these settings to your own domains with appropriate certificates.

Please note that in addition to pointing DNS A records for the corresponding domain names to these servers,
since edgedomain and directdomain also run their own name servers (due to the fact that the certificates need to be published in the DNS for direct) - you may have to add glue records for these two domains as well pointing to the corresponding ips.  Finally, */opt/ttp/application.properties* and */opt/ttp/smtptestcases.json* need to be updated to reflect these domain changes.

#### Direct certificate settings for your domain
Pls update /opt/certificates folders:

1. good/aia folders with appropriate certificates for your domain for the [Direct Send component](https://ttpedge.sitenv.org/ttp/#/direct/send). Populate the good folder with the security cert (PKCS#12) for edgedomain. Use the same certs for the next step in creating the edgeserver domain which publishes the certs to DNS. If you want to update the downloadable URLs shown in the in the [ETT direct page](https://ttpedge.sitenv.org/ttp/#/direct), you have to update the /opt/ttp/direct_certificates_links.json correspondingly. 

2. Also these certs need to be published to the DNS by following the the instructions [here](https://github.com/meaningfuluse/mu2/blob/master/transport/direct-hello-world.md)
for these two servers:

- Create the domain for edgeserver.
http://edgeserver-ip:8081/config-ui 
credentials: admin/adm1nD1r3ct
Update the trust anchors and certificates for your edgeserver domain.

- Create the domain for directserver.
http://directserver-ip:8081/config-ui 
credentials: admin/adm1nD1r3ct
Update the trust anchors and certificates for your directserver domain.

3 . In addition, follow the instructions from the above guide to create a user called *hisptesting* 
  in the directserver James - this is the account from which ETT communicates to the Receiving HISP test cases. If you are using address bound certificate for this domain, you may need to create a certificate
  and upload that as well.

After you complete the above steps successfully, you should be able to view their certs in the DNS

$ dig directserver CERT

$ dig edgeserver CERT

#### SSL configurations for mutual-TLS for XDS
Pls update /opt/certificates/xdr files: keystore, keystore.p12, key.pem, cert.pem


#### James server configuration
Create users for your domain and populate the mailboxes for IMAP:
addusers.sh and the mailbox contents for the user accounts [here] (https://github.com/siteadmin/ett/tree/resources/installation-resources/james)

#### Optional: SSL configurations for HTTPS 

SSL can be enabled through apache and/or springboot combination.
Pls update /opt/ttp/application.properties, /opt/certificates/private and/or /etc/apache2 conf files.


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
  cd /opt/direct/apache-james-3.0-beta4/bin
  sudo ./james start
```
  


#### Maintenance notes
1. Please remove /opt/ttp/ccda_objectives.txt to reflect the refresh github resources periodically.
2. Please avail these logs for troubleshooting
     ett - /opt/ttp/logs/catalina.out @edgeserver

     toolkit - /opt/tomcat7/logs/catalina.out @edgeserver

     DNS issues for edgeserver - /opt/tomcat7/logs/catalina.out @edgeserver

     james issues - /opt/james/logs @jamesserver

     validator - /opt/tomcat7/logs/catalina.out @jamesserver
3. The toolkit may need periodic updates; more info can be found [here](https://github.com/usnistgov/iheos-toolkit2)
   Also the ccda validator updates are available [here](https://github.com/siteadmin/referenceccdavalidator/releases)
   and the technical Support [here](https://groups.google.com/d/forum/edge-test-tool) or edge-testing-tool@googlegroups.com


