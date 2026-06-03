# Labs for level 1 class

### Template for commands (up arrow is your friend)
### Always get prerequisites
    Invoke-AtomicTest T####.00# -GetPrereqs
    Invoke-AtomicTest T####.00# -TestNumbers # -GetPrereqs
### Then execute 
    Invoke-AtomicTest T####.00# -TestNumbers #
***

## [Execution](https://attack.mitre.org/techniques/T1204)
[Malicious File](https://attack.mitre.org/techniques/T1204/002/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1204.002#atomic-test-5-office-launching-bat-file-from-appdata)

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

## Persistence [Create or Modify System Process](https://attack.mitre.org/techniques/T1543)
[Windows Service](https://attack.mitre.org/techniques/T1543/003/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1543.003/)

### Copy to powershell
    Invoke-AtomicTest T1543.003 -TestNumbers 2

> What artifact do you see?

#### What did we do?
***
<img width="600" height="750" alt="T1543_003_test2_service_install_cmd" src="https://github.com/user-attachments/assets/c445c0d9-8b33-4fe7-8870-00899a4717d5" />

#### Notes:
>
> Steps 1–4 represent the pre-test delivery phase — the binary is pulled from GitHub via Invoke-WebRequest as a prerequisite before the actual test commands run.\
> Steps 5–6 are the sc.exe create half — this writes the service configuration into the registry under HKLM\SYSTEM\CurrentControlSet\Services\, which is what gives the service persistence across reboots.\
> Steps 7–8 are the sc.exe start half — the Service Control Manager (SCM) reads the registry entry and spawns the binary as a new process.\
> Step 9 is the key payoff: because services are executed under SYSTEM privileges regardless of who created them, the attacker gains a foothold running at the highest local privilege level on the machine.\

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***
<IMAGE>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:

## [User Execution](https://attack.mitre.org/techniques/T####)
[Malicious File](https://attack.mitre.org/techniques/T####/00#/)

[Atomic Test]( )

### Copy to powershell
    Invoke-AtomicTest T####.00# -TestNumbers #
> Question?
> Drill down to the numbered directory
> What artifact do you see?

#### What did we do?
***

<image>

#### Notes:


