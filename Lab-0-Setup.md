# Only if you arrived here from a 2012r2 with IE lockdown installed
* open a powershell as administrator
* fix the red color
    $Host.PrivateData.ErrorForegroundColor = 'Yellow'
* copy this URL to the browser and add the exception if necessary
* https://ftp.mozilla.org/pub/firefox/releases/52.9.0esr/win64/en-US/Firefox%20Setup%2052.9.0esr.exe
* once downloaded run the file to install

    
***
# My image will reboot every hour - it does not have a license.

# Build Windows 2012 R2 or use my image
## All installs are easier with cut and paste
* do this set of instructions by opening this github page inside you windows machine
* remember to use chrome or firefox
* From github.com/deanbushmiller/ATTACK
* Click Code | download zip
* navigate to download folder in the file explorer
* Right-click the ATTACL-main.zip choose extract all
* Click Extract to default location

# Normal lab setup 
## Open lab machine to this page
## Open File browser:
> C:\Users\Administrator\AppData\Local\Temp
## Open Notepad and copy these commands to it an save to desktop
    RUN POWERSHELL AS ADMIN
### First Time command 1
    [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
### First Time command 2
    IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing); Install-AtomicRedTeam -getAtomics -Force
### Every new powershell makes it viewable (sometimes you get an error on restart, up arrow and do it a second time)
    $Host.PrivateData.ErrorForegroundColor = 'Yellow'; if ($?) {Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force}

# Layout of interface and applications
## If the machine reboots all of the windows are closed
### Run power shell as administrator. This is where most of the labs break.
## You have 5 interfaces to juggle during labs
### event viewer, power shell, file explorer, notepad for copy paste, Excel for reviewing atomic logs
### I set up overlapping windows

<img width="1721" height="965" alt="layout-attack-lab" src="https://github.com/user-attachments/assets/f5f47e0b-3f0c-4c9f-90aa-9a81ee8d459e" />



# Extras
## Install putty and generate keys For 1552.002 #2
* https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
* Choose & download MSI (‘Windows Installer’) 64-bit x86
* open powershell
* type puttygen.exe
* choose RSA & click generate
* wiggle mouse
* no passphrase (because we are playing the part of a silly noob)
* save and download both keys

## build PGP pub and priv, download locally or use the key set inside the ATTACL-main.zip from above
* https://pgptool.org/
* if you want to build a key ring you could pull dead keys from https://keyserver.ubuntu.com/

## Install config files for sysmon

* test-sysmon-config.xml located in github download  under \Lab-sysmon
* copy file to C:\Windows\Sysmon\
## Install Sysmon
* old version https://web.archive.org/web/20230227175432/https://download.sysinternals.com/files/Sysmon.zip
* https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon
* Read what sysmon does
* at Command prompt run as administrator
* cd C:\Users\Administrator\Download
* copy Sysmon\*.* C:\Windows\
### execute sysmon install with config file
* C:\Windows\Sysmon\sysmon -accepteula -i C:\Windows\Sysmon\test-sysmon-config.xml

### Confirm sysmon running
* Open Powershell as administrator
* get-service -Name Sysmon
* NOTE in a production environment you might dig into services, and set recovery actions for failure
* Or even shutdown and restart if someone is tampering with this service

### Configure Windows event viewer Custom View
* open event viewer
* Right-click Custom View
* Choose Create Custom View
* Radio button By Log Event Log 
* click Dropdown Expand Applications and Services | Microsoft | Windows
* Check Sysmon
* Click outside dropdown to dismiss
* confirm Event Logs: is populated with Microsoft-Windows-Sysmon/Operational
* Click OK
* Name the custom log Sysmon
* Click OK

### Download and unzip https://github.com/olafhartong/sysmon-modular
* watch https://www.youtube.com/watch?v=Cx_zrM8Hu7Y (20 minutes)



