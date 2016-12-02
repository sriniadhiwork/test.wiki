
## Edge server installation steps
####Prerequisites:
1. Java 8 openjdk (installation steps Appendix A)
2. Tomcat 7 (installation steps Appendix B).
3. Mysql database (installation steps Appendix C).
4. Name server (installation steps Appendix d).

####Installation.
1. Navigate to the ETT’s downloadable and executable .jar file (ett.jar) located in the directory located [here](https://github.com/siteadmin/ett/releases). The needed configuration information (contained within the application properties file) is [here](https://github.com/siteadmin/ett/blob/resources/installation-resources/application.properties).

```
     # create /opt/ttp/logs (-p for parents create, if not present)
     # also, opt is the parent directory; but if you choose a different dir, configure ttpservice accordingly
     sudo mkdir -p /opt/ttp/logs
     sudo cp downloaded-ett.jar /sites/ttp
     sudo cp downloaded-application.properties /opt/ttp
     sudo cp downloaded-ttpservice /etc/init.d    
     sudo chmod u+x /etc/init.d/ttpservice
```



## James server installation steps
## Direct RI server installation steps
The original document for the installation steps is [here]
(https://github.com/meaningfuluse/mu2/blob/master/transport/direct-hello-world.md)



## Appendix A
1. Install Java 8 openjdk.

    ```
    sudo add-apt-repository ppa:openjdk-r/ppa
    sudo apt-get update
    sudo apt-get install openjdk-8-jdk
    sudo update-alternatives --config java
    sudo update-alternatives --config javac
    Make sure that java -version points to the installed Java 8 openjdk.
    ```
    In case of package errors, you can try
    ```
    sudo rm /var/lib/apt/lists/* -vf
    sudo apt-get update
    ```

## Appendix B - Tomcat 7 installation

    `sudo apt-get install tomcat7`


Recommendation: Certain versions of tomcat seem to have issues, so please use tomcat-7.0.53 available [here](https://github.com/siteadmin/ett/blob/resources/installation-resources/tomcat7/apache-tomcat-7.0.53.tar.gz).
    `sudo tar zxvf /opt/installs/apache-tomcat-7.0.53.tar.gz`

1. XDS Toolkit requires additional configuration in the server.xml:

2. MDHT Validator requires additional configuration.


## Appendic C - MySQL installation

1. Install mysql

     ```
     sudo apt-get install mysql-server [root password set to: <amimysqlroot>]]
     sudo mysql_secure_installation
     sudo mysql_install_db
     sudo mysql -u root -p 
     create database direct
     create user 'direct'@'localhost' identified by ''
     grant all on direct.*  to direct
     ```
  
     Database schema can be found [here](https://github.com/edge-tool/ett/wiki/Database-Schema). Saving this in a file createdb.sql, you can run this myqsql command:

    `mysql direct -u direct < createdb.sql`
   
