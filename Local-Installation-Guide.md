
## Edge server installation steps
####Prerequisites:
1. Java 8 openjdk (installation steps Appendix A)
2. Tomcat 7 (installation steps Appendix B).
3. Mysql database (installation steps Appendix C).
4. Name server (installation steps Appendix d).

####Installation.
1. Navigate to the ETT’s downloadable and executable .jar file (ett.jar) located in the directory located [here](https://github.com/siteadmin/ett/releases). The needed configuration information (contained within the application properties file) is [here](https://github.com/siteadmin/ett/blob/resources/installation-resources/application.properties).

```
     sudo mkdir /sites
     sudo mkdir /sites/ttp
     sudo mkdir /sites/ttp/logs
     sudo cp downloaded-ett.jar /sites/ttp
     sudo cp downloaded-application.properties /sites/ttp
     sudo cp downloaded-ttpservice /etc/init.d    
```



## James server installation steps
## Direct RI server installation steps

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
   
