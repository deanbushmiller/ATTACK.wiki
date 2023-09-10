# Only if you arrived here from a 2012r2 with IE lockdown installed
* open a powershell as administrator
* fix the red color
    $Host.PrivateData.ErrorForegroundColor = 'Yellow'
* copy this script  (installs firefox)
## BETA testing
***
    '$workdir = "c:\installer\"
    
    If (Test-Path -Path $workdir -PathType Container)
    { Write-Host "$workdir already exists" -ForegroundColor Red}
    ELSE
    { New-Item -Path $workdir  -ItemType directory }
    
    $source = "https://ftp.mozilla.org/pub/firefox/releases/52.9.0esr/win64/en-US/Firefox%20Setup%2052.9.0esr.exe"
    $destination = "$workdir\firefox.exe"
    
    if (Get-Command 'Invoke-Webrequest')
    {
         Invoke-WebRequest $source -OutFile $destination
    }
    else
    {
        $WebClient = New-Object System.Net.WebClient
        $webclient.DownloadFile($source, $destination)
    }
    
    Start-Process -FilePath "$workdir\Firefox%20Setup%2052.9.0esr.exe" -ArgumentList "/S"
    
    Start-Sleep -s 35
    
    rm -Force $workdir/firefox*'
***

# Build Windows 2012 R2 or use my image
## All installs are easier with cut and paste
* do this set of instructions by opening this github page inside you windows machine
* remember to use chrome or firefox
* From github.com/deanbushmiller/ATTACK
* Click Code | download zip
* navigate to download folder in the file explorer
* Rightclick the ATTACL-main.zip choose extract all
* Click Extract to default location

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



