# Labs for level 1 class

## Template for commands (up arrow is your friend)
## Always get prerequisites
    Invoke-AtomicTest T####.00# -GetPrereqs
    Invoke-AtomicTest T####.00# -TestNumbers # -GetPrereqs
## Then execute 
    Invoke-AtomicTest T####.00# -TestNumbers #
***

## [Techniques](https://attack.mitre.org/techniques/enterprise)
[Enterprise](https://attack.mitre.org/techniques/enterprise)
[User Execution](https://attack.mitre.org/techniques/T1204)
[Malicious File](https://attack.mitre.org/techniques/T1204/002/)

## [Atomic Test](https://www.atomicredteam.io/docs/atomics/T1204.002#atomic-test-5-office-launching-bat-file-from-appdata)

### Copy to powershell
    Invoke-AtomicTest T1204.002 -TestNumbers 1
> Why did it fail? What can you do about it?

***
    Invoke-AtomicTest T1204.002 -TestNumbers 5
> goto C:\Users\Administrator\AppData\Local\Temp\
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***


<img width="600" height="700" alt="atomic_test5_no_cleanup" src="https://github.com/user-attachments/assets/5b7e41ff-80de-486a-844c-c46934f4f9d7" />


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

