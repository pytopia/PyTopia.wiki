# **WSL installation guideline**

## What is Windows Subsystem For Linux (WSL)?

The Windows Subsystem for Linux (WSL) is a feature of the Windows operating system that enables you to run a Linux file system, along with Linux command-line tools and GUI apps, directly on Windows, alongside your traditional Windows desktop and apps. See the about page for more details.

## Why would I use WSL?
The Windows operating system is used by many of the machines we work with every day.
Furthermore, many essential specialist software programs in the field of research have a Windows version but no Linux counterpart.
Dual booting a computer, on the other hand, is time consuming and complex for the typical user.
Switching between Windows and Linux consumes a lot of energy from the user.WSL, on the other hand, uses fewer resources in the virtual machine than Linux and significantly reduces system slowdowns.
However, utilizing Linux appears to be essential for data science projects, WSL2 remains an attractive solution. 

## How can I install WSL?
To use WSL You must use the 64-bit version of Windows 10 and update your windows. 
To update to WSL 2, you must be running Windows 10.
* For x64 systems: Version 1903 or higher, with Build 18362 or higher.
* For ARM64 systems: Version 2004 or higher, with Build 19041 or higher.

### Step 1: Enable the "Windows Subsystem for Linux" functionality:
RUN PowerShell as administrator and use the command below:
```PowerShell
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -norestart
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all
```
![powershell_virtualization_wsl2](https://user-images.githubusercontent.com/82142947/147591603-bbfc4fe5-c44b-4e5e-8259-1bcaadfdcc28.jpg)

**Ensure that your device virtualization functionality is enabled in the BIOS.** 

### Step 2 :Set WSL 2 as your default version
Open PowerShell and run this command to set WSL 2 as the default version when installing a new Linux distribution:
```PowerShell
wsl --set-default-version 2
```

### Step 3 : Install WSL
* You can easily use the Microsoft Store to download and install **Ubuntu 20.04 LTS**

![ubuntu_microsoft_stroe](https://user-images.githubusercontent.com/82142947/147591567-bf93d0d4-2813-40b4-ac52-6b1931949815.jpg)

OR

* You may also manually install the wsl by downloading the installation file from [This LINK.](https://docs.microsoft.com/en-us/windows/wsl/install-manual). 

![ubuntu_install_manually](https://user-images.githubusercontent.com/82142947/147591732-ca318bb5-ebbf-46d0-8d0a-12af3c4225ee.jpg)

### Step 4 : Set Username and Password 
Set and remember your username and password. Note that the **\*** characters you normally see when entering passwords are not visible when entering passwords, but WSL receives your password correctly. 

![wsl_set_pswd](https://user-images.githubusercontent.com/82142947/147591786-66eb088c-133e-42ef-a72a-fe6eaf5afc22.jpg)

### Step 5 
Your WSL is ready to use! 

There is one more optional step that I recommend you take.
Install **Windows Terminal** to have several tabs in a single window and more flexibility over fonts, styles, and backgrounds. 
You can download it from **Microsoft Store** or download and install it manually from [This Repo](https://github.com/microsoft/terminal/releases):
[Microsoft.WindowsTerminal_1.11.3471.0_8wekyb3d8bbwe.msixbundle](https://github.com/microsoft/terminal/releases/download/v1.11.3471.0/Microsoft.WindowsTerminal_1.11.3471.0_8wekyb3d8bbwe.msixbundle)

![wsl_windows_terminal](https://user-images.githubusercontent.com/82142947/147591825-d81a3b5d-c611-4a40-b7a5-c492e67e62b2.jpg)

## How can I uninstall WSL?
* Step 1 : RUN PowerShell as administrator and use the command below:
```PowerShell
wsl --unregister Ubuntu-20.04
```
* Step 2 : Go to the **Settings** --> **Add or Remove Programs** --> **Uninstall Ubuntu 20.04**
