------------------------------------

| Version | Date | Author | Edition Reason |
| ------ | ---- | ------ | ---------------- |
| 1.0 | 20/03/2017 | Hugo Neves de Carvalho | Creating the environment setup |
| 1.1 | 21/03/2017 | Matheus Joranhezon | English Translation |
| 1.2 | 22/03/2017 | Matheus Joranhezon | Adding MongoDB |
| 1.3 | 25/03/2017 | Hugo Neves de Carvalho | Adding Android SDK |
| 1.4 | 04/04/2017 | Vitor Gomes de Menezes | Revision
------------------------------------


## 1. Node.js Installation

We will start by installing Node.js with the __v6.10.0__ version.  
To install __NodeJS__, insert the following commands on the terminal:
```
$ curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```
  
Having successfully applied the commands, verify you installed the following versions:
```
$ nodejs -v
v6.10.0

$ npm -v
3.10.10
```
## 2. Installing cordova and ionic

Now we will install the __Cordova and Ionic__ frameworks.
  
Insert the following command on your terminal:
```
$ sudo npm install -g ionic cordova
```
  
After the successful installation, verify if you have the following versions:
```
$ ionic -v
2.2.1

$ cordova -v
6.5.0
```

__The setup is now finished!__

## 3. Testing the installation

We will now create an app test to check if the installation was really successful. First, create the project with the following command: 
```
$ ionic start Test1 --v2
```
  
Access the directive you created and run the ionic server:
```
$ cd Test1
$ ionic serve
```
  
To check your successful setup open your browser and navigate to: http://localhost:8100/. You will now see a default layout.

## 4. Installing MongoDB

### 4.1. Adding a package management key

First you have to add an key that will be used in the package management system. Run the following command:

```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6
```

### 4.2. Creating a file list for MongoDB

Run the following command for your specific version of ubuntu:

Ubuntu 12.04

```
echo "deb [ arch=amd64 ] http://repo.mongodb.org/apt/ubuntu precise/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list
```

Ubuntu 14.04

```
echo "deb [ arch=amd64 ] http://repo.mongodb.org/apt/ubuntu precise/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list
```

Ubuntu 16.04

```
echo "deb [ arch=amd64,arm64 ] http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list
```

### 4.3. The installation itself

Now we have to update our system with the repository we just added to it, to only then perform the installation itself. Run the following commands:

```
sudo apt-get update
sudo apt-get install -y mongodb-org
```

### 4.4. Mongodb orientations

To start the service and use the database directly, run the following commands:

```
sudo service mongod start
mongo
```

To stop the service simply run the following command:

```
sudo service mongod stop
```

## 5. Android SDK

Android SDK is responsible to provide for ionic the dependencies to build an android app to run at multiples devices.

### 5.1. Installing Android SDK

We are going to use the most recent version of SDK. The download is available [here](https://developer.android.com/studio/index.html) (at the end of page).

After the download is complete, open your terminal bash and unzip the file.
```
$ unzip tools_r25.2.3-linux.zip 
```

Browse into the __tools__ directory and run *android*.
```
$ cd /tools
$ ./android
```

## 5.2. Configuration of Android SDK

Now, the window of Android SDK manager will appear to you. This manager helps us control the versions of Android Operational system (S.O.), here in SDK known as API, that the project needs. The S.O. requirements are:  
__Android 4.1.2__- minimum version  
__Android 5.1.1__- target version  
__Android 7.1.1__- most recent version  

To decide those versions, we took data from [here](https://developer.android.com/about/dashboards/index.html).

So, now you should select the right packages at SDK manager. They are:  
__Tools__  
Android SDK Tools 25.2.5  
Android SDK Platform-tools 25.0.4  
Android SDK Build-tools 25.0.2  

[[images/ToolsSDKExamples.png]]
  
__APIs__  
Android 7.1.1 (API 25)  
SDK Platform 25  
[[images/API25SDKExamples.png]]
  

Android 5.1.1 (API 22)  
SDK Platform 22  
[[images/API22SDKExamples.png]]
  

Android 4.1.2 (API 16)  
SDK Platform 16  
[[images/API16SDKExamples.png]]

After selecting the right ones, hit the button *Install N packages* (N is total number of packages to install). Accept licenses and wait until the process ends.

If you got sucess in this part, now you should setup an environment variable at your bashrc file.

```
export ANDROID_HOME=<folder where you unziped android sdk>
```

## 5.3 Testing your Android SDK configuration

After all that, we can test our configuration by running some ionic project, for example the one we create to check if ionic installation had sucess.

First we need to add an android platform at ionic project.
```
$ ionic platform add android
```

Now, build it.

__P.S.:__ Check the jdk(java) version that you have installed, because this ionic version just works with jdk 1.8 or grater to build android apps. Please, if you don't have it install. You can check your version by:
```
$ java -version
```
or
```
sudo update-alternatives --config java
```

Now go ahead and execute:

```
$ ionic build android
```

If those two steps runned without issues, plug your android device into your computer and execute:
```
$ ionic run android
```

Wait and see, the app you created is now running at your device.
