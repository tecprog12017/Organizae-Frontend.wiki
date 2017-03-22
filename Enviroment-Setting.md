------------------------------------

| Version | Date | Author | Edition Reason |
| ------ | ---- | ------ | ---------------- |
| 1.0 | 20/03/2017 | Hugo Neves de Carvalho | Creating the enviroment setting |
| 1.1 | 21/03/2017 | Matheus Joranhezon | English Translation |
| 1.2 | 22/03/2017 | Matheus Joranhezon | Adding MongoDB |
------------------------------------


## 1. Node.js Installation

We will start the setting by installing the Node.js with the __v6.10.0__ version.  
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
  
After the successfull installation, verify if you have the following versions:
```
$ ionic -v
2.2.1

$ cordova -v
6.5.0
```

__The setting is now finished!__

## 3. Testing the installation

We will now create an app test to check if the installation was really successfull. First, create the project with the following command: 
```
$ ionic start Test1 --v2
```
  
Access the directive you created and run the ionic server:
```
$ cd cutePuppyPics
$ ionic serve
```
  
To check your succesfull setting open your browser and navigate to: http://localhost:8100/. You will now see a default layout.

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