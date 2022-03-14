## What is ManogoDB? 
MongoDB is a source-available cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with optional schemas. MongoDB is developed by MongoDB Inc. and licensed under the Server Side Public License.

## How to Install MongoDB?
Installing MongoDB on WSL using the original document is inconvenient and ineffective, thus we recommend that you use the methods below:

Mongo DB can be used in the two ways.

1. Install MongoDB on WSL and connect to it over 127.0.0.1:27017 .
2. Install MongoDB on Windows and configure it to use a WSL IP. 

## Install MongoDB on WSL :

### Step 0 :Delete previous Mongo installations:

If you have previously unsuccessfully installed Mongo DB on WSL, delete it. 

```bash
sudo rm -rf /etc/apt/sources.list.d/mongo* 
```
```bash
sudo apt purge mongodb-database-tools mongodb-mongosh mongodb-org* -y
```
### Step 1: MongoDB GPG Key
Import the MongoDB public GPG Key from
```bash
wget -qO - https://www.mongodb.org/static/pgp/server-5.0.asc | sudo apt-key add -
```
The operation should respond with an OK.

### Step 2: Create the list file for your version of Ubuntu:
* Ubuntu 20.04 : 
```bash
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/5.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-5.0.list
```

* Ubuntu 18.04 : 
```bash
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/5.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-5.0.list
```

### Step 3: Reload local package database:
```bash
sudo apt-get update -y
```

### Step 4: Install MongoDB
```bash
sudo apt install -y mongodb-org
```
### Step 5: In the following order, enter the commands: 
```bash
sudo rm -f /etc/init/mongodb.conf
```
```bash
sudo rm -f /etc/init/mongod
```
```bash
sudo curl --http1.1 https://raw.githubusercontent.com/mongodb/mongo/master/debian/init.d --output /etc/init.d/mongod
```
```bash
sudo chmod 755 /etc/init.d/mongod
```
```bash
sudo mkdir -p /data/db
```
```bash
sudo chown -R mongodb:mongodb /data/db
```
***
Mongo installation is complete, you can now use the Mongo service using the following commands:
```bash
sudo service mongod start
```
```bash
sudo service mongod stop
```
You can also use the  "MongoDB for VS Code" Extension in "VScode" to better connect and display the Mongo database. 
![photo_2021-12-29_15-13-29](https://user-images.githubusercontent.com/82142947/147658901-0840c023-b029-4637-963e-228d39ae86aa.jpg)

## Install MongoDB on Windows :

### Step 1: Install MongoDB Community Server
 Use [this link to get the MongoDB Community Server](https://www.mongodb.com/try/download/community).
When installing, ensure that MongoDB Compass is installed and that Mongo is installed as a network service. 

### Step 2 : Install MongoDB Shell
Using this link, you can download and install the [Windows version of MongoDB Shell](https://www.mongodb.com/try/download/shell). 

### Step 3 : Give write permission to the mongod.cfg
Right-click on the 
`C:\Program Files\MongoDB\Server\5.0\bin\mongod.cfg`
file and open Properties. From the Security tab, click Edit, then select USERS from the page that opens, check Write and save the settings. 

![image](https://user-images.githubusercontent.com/82142947/147660871-01700f10-efb6-4cdf-b43e-a4e6f4cb5741.png)

### Step 4 : Allow MongoDB Server through firewall
From the Start menu, select Firewall and Network Protection, then select Allow an app through firewall. Click the change setting button to apply the changes. Then select the Allow another App option and the file
```C:\Program Files\MongoDB\Server\5.0\bin\mongod.exe```
Add it to the list and select both public and private checkboxes, then save the settings by pressing the OK button. 

![image](https://user-images.githubusercontent.com/82142947/147661344-aea0dc34-75ff-4b58-9947-c662a23882eb.png)

### Step 5 : Build Mongo Finder Script:
To create the `~/findmongo` file, enter the following command entirely in the terminal. 

```bash
echo 'echo "Mongo Bash Script"
cd /mnt/c/Program\ Files/MongoDB/Server
cd $(ls -d */|head -n 1)
cd bin
export MONGO_HOST=$(cat /etc/resolv.conf | grep nameserver | sed "s/nameserver\ //")
sudo cp mongod.cfg ~/.mongod_temp.cfg
sed  -i "s/[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}/$MONGO_HOST/" ~/.mongod_temp.cfg
sudo cat ~/.mongod_temp.cfg > mongod.cfg
echo "host: $MONGO_HOST  port:27017"
cd' > ~/findmongo
```

### Step 6 : Run findmongo
Enter the following command to configure mongo and display the mongo IP and port: 
```bash
source ~/findmongo
```
![image](https://user-images.githubusercontent.com/82142947/147662352-b21519f7-bd11-4e49-b366-8166fc1e5816.png)

### Step 7 : Start MongoDB Server Service:
Now, to check the status of the mongoDB Server service, open the **Services** from the Start menu. Check the status of the "Mongo MongoDB Servers". stop the Mongo service and restart it to get it **running** again.

![image](https://user-images.githubusercontent.com/82142947/147662695-5b6301ab-f832-4655-be8a-dae8e9dfd71c.png) 

### Step 8 : Using MongoDB
Use the Mongo database using the IP and port you obtained in step 6 
```python
# Python code
import pymongo
client = pymongo.MongoClient(host="172.27.0.1", port=27017)
```
We may utilize the ```$MONGO_HOST``` environment variable to prevent to enter the correct the IP address in Python code every time we restart the system: 
```python
import os
import pymongo

client = pymongo.MongoClient(
             host=os.environ['MONGO_HOST'],
             port=27017
         )
```
You can also use the [MongoDB for VScode] Extension to monitor the database, as well as the **MongoDB Compass** software, which was installed by default when installing Mongo. 

![image](https://user-images.githubusercontent.com/82142947/147663415-e096eaec-c24e-458e-803a-d6b85c5413d4.png)

***
Important Note:
Step 6 and 7 need to be repeated each time the system is restarted:
that's mean you should run this command in terminal:
```bash
source ~/findmongo
```
**And restart MongoDB Server from the Service app in windows**

