## What is the Anaconda?
Anaconda is a distribution of the Python and R programming languages for scientific computing, that aims to simplify package management and deployment. The distribution includes data-science packages suitable for Windows, Linux, and macOS.

## Why I should use anaconda for data science?
It provides all of the essential packages used in scientific computing in a handy package, eliminating the need to install them all individually with their dependencies. 

## How to install Anaconda 

### Step 1: make sure you are non-root use
Before you begin, you should have a non-root user with sudo capabilities set up on your server. 

To make sure you are not a root user, enter the following command:
```bash
whoami
```
The output of the following command must be something other than root 

### Step 2: Download Anaconda
To download the latest version of Anaconda, you can use the following link: 

[https://repo.anaconda.com/archive/](https://repo.anaconda.com/archive/)

In this step, we first enter the `/tmp` folder and download the latest version of Anaconda with the following commands. You can download the Anaconda installation file in any other desired folder, but as a best practice, it is better to download unimportant installation files in the `/tmp` folder that will be deleted after the system reboots. 
```bash
cd  /tmp
```
```bash
curl https://repo.anaconda.com/archive/Anaconda3-2021.11-Linux-x86_64.sh --output anaconda.sh
```
### Step 3: Verify that the download was successful. 
We verify the file hash to ensure that the file we downloaded matches the version we're looking at.
The hash of the file should be the same as the hash shown below. 
```bash
sha256sum  /tmp/anaconda.sh
```
```fedf9e340039557f7b5e8a8a86affa9d299f5e9820144bd7b92ae9f7ee08ac60```

You can access different hash versions of Anaconda through this link .

[https://docs.anaconda.com/anaconda/install/hashes/all/](https://docs.anaconda.com/anaconda/install/hashes/all/)

### Step 4: Install Anaconda
Install Anaconda in the Home directory `/home/your-username/anaconda3` with the following command: 

```bash
bash /tmp/anaconda.sh -u -b -p $HOME/anaconda3
```

### Step 5: Run Anaconda with the following command:

```bash
source ~/anaconda3/etc/profile.d/conda.sh
```

### Step 6: Add anaconda to bashrc or zshrc
if your Ubuntu shell is Bash, just run the following command:
```bash
conda init bash
```
But if your Ubuntu shell is ZSH, Enter the following command:
```bash
conda init zsh
```
***
### Your Anaconda is ready to use:

![image](https://user-images.githubusercontent.com/82142947/147681272-a83050f8-ae8c-41b8-aa99-a7db08aac9b0.png)
