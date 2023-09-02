# Build Windows 2012 R2 or use my image
## All installs are easier with cut and paste
* do this set of instructions by opening this github page inside you windows machine
* remember to use chrome or firefox

## Install config files for sysmon
* test-sysmon-config.xml located in github download  under \Lab-sysmon
* copy file to C:\Windows\Sysmon\
## Install Sysmon
* https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon
* Read what sysmon does
* at Command prompt run as administrator
* cd C:\Users\Administrator\Download
* copy Sysmon\*.* C:\Windows\
### execute sysmon install with config file
* C:\Windows\Sysmon\sysmon -accepteula -i C:\Windows\Sysmon\test-sysmon-config.xml

### Confirm sysmon running
Open Powershell as administrator
get-service -Name Sysmon


