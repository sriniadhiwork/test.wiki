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