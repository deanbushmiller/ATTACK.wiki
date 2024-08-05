# Labs for level 1 class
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

## Template for command (up arrow is your friend)
    Invoke-AtomicTest T####.00# -GetPrereqs

***

    Invoke-AtomicTest T####.00# -TestNumbers #
### Part 1
#### Execution
    Invoke-AtomicTest T1204.002 -TestNumbers 1
> Why did it fail? What can you do about it?

***

    Invoke-AtomicTest T1204.002 -TestNumbers 8
> goto C:\Users\Administrator\AppData\Local\Temp\
> Drill down to the numbered directory
> What artifact do you see?
#### Persistence
    Invoke-AtomicTest T1543.003 -TestNumbers 2
#### Privilege Escalation
    Invoke-AtomicTest T1055.001 -TestNumbers 1
### Part 2
#### Defense Evasion
    Invoke-AtomicTest T1564.001 -TestNumbers 3
#### Discovery
    Invoke-AtomicTest T1518.001 -TestNumbers 1

***

    Invoke-AtomicTest T1518.001 -TestNumbers 2

***

    Invoke-AtomicTest T1518.001 -TestNumbers 5
#### Lateral Movement
#### Collection
    Invoke-AtomicTest T1113 -TestNumbers 6
#### Command and Control
    Invoke-AtomicTest T1106 -TestNumbers 9

***

    Invoke-AtomicTest T1106 -TestNumbers 10

