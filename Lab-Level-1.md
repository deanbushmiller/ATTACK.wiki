# Labs for level 1 class

### Template for commands (up arrow is your friend)
### Always get prerequisites
    Invoke-AtomicTest T####.00# -GetPrereqs
    Invoke-AtomicTest T####.00# -TestNumbers # -GetPrereqs
### Then execute 
    Invoke-AtomicTest T####.00# -TestNumbers #
***

## [Execution](https://attack.mitre.org/tactics/TA0002) 
[User Execution](https://attack.mitre.org/techniques/T1204)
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

## [Persistence](https://attack.mitre.org/tactics/TA0003)
[Create or Modify System Process](https://attack.mitre.org/techniques/T1543)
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


## [Privilege Escalation](https://attack.mitre.org/tactics/TA0004)
[Boot or Logon Autostart Execution](https://attack.mitre.org/techniques/T1547)
[Port Monitors](https://attack.mitre.org/techniques/T1547/010/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1547.010)

### Copy to powershell
    Invoke-AtomicTest T1547.010 -TestNumbers 1
> What artifact do you see?

#### What did we do?
***

<img width="600" height="750" alt="T1547_010_test1_port_monitor_persistence" src="https://github.com/user-attachments/assets/e0e5aa9e-a4a7-49a4-9856-8dbff24c33da" />


#### Notes:
> Steps 1–2 are the pre-test delivery phase — the malicious PortMonitor.dll must already be on disk before the single-command test runs. In a real attack this would arrive via a dropper or prior access.\
Step 3–4 is the entire atomic test — a single reg add command writes a new subkey AtomicRedTeam under HKLM\SYSTEM\CurrentControlSet\Control\Print\Monitors with a Driver value pointing to the DLL. That's all it takes to establish persistence.\
Steps 5–6 highlight what makes this technique stealthy — nothing happens immediately. The payload only triggers on the next reboot, making it harder to correlate with the original registry write.\
Steps 7–9 show the boot-time execution chain: spoolsv.exe (the Windows Print Spooler) reads all subkeys under Print\Monitors at startup and loads their Driver values as DLLs — inheriting its own SYSTEM-level privileges in the process.\

## [Stealth](https://attack.mitre.org/tactics/TA0005)
[Hide Artifacts](https://attack.mitre.org/techniques/T1564)
[Hidden Users](https://attack.mitre.org/techniques/T1564/002/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1564#atomic-test-3---create-an-administrator--user-with-a-space-on-the-end)

### Copy to powershell
    Invoke-AtomicTest T1564.002 -TestNumbers 3
> What artifact do you see?

#### What did we do?
***
<img width="600" height="750" alt="T1564_test3_administrator_space_user" src="https://github.com/user-attachments/assets/e67f28a6-00bb-4068-92a9-cacbf0827c7a" />

#### Notes:
> The entire atomic test is a single command — New-LocalUser -Name "Administrator " -NoPassword — making it one of the simplest tests in the library. The diagram reflects the real-world context around that one command.\
Steps 3–4 are where the trick lives. Windows SAM treats "Administrator " (with a trailing space) as a legally distinct username from "Administrator", so it creates the account without complaint. The space is invisible to most enumeration tools.\
Step 6 is the evasion payoff — standard tools like net user, Get-LocalUser, and the Users control panel either strip the trailing space on display or fail to match it, effectively hiding the account from casual inspection.\
Steps 7–8 show why defenders should care: the account is fully functional for authentication even though it's invisible to most audit queries, giving an attacker durable, low-visibility persistence.\
No password is set (-NoPassword), which means the account is immediately usable without any credential to crack or remember.\

## [Defense Impairment](https://attack.mitre.org/tactics/TA0112)
[Disable or Modify Tools](https://attack.mitre.org/techniques/T1685)
[Clear Windows Event Logs](https://attack.mitre.org/techniques/T1685/005/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1685.005)

### Copy to powershell
    Invoke-AtomicTest T1685.005 -TestNumbers 1

> What artifact do you see?

#### What did we do?
***
<img width="600" height="700" alt="T1685_005_test1_clear_logs" src="https://github.com/user-attachments/assets/ac34d90b-71e5-4247-8678-99e42efd903a" />

#### Notes:
> This is a single command — wevtutil cl System — making it one of the simplest atomics in the library. The diagram fills in the real-world context around that one call.\
The middle lane is the Windows Event Log Service (not a network path), since all interaction here is local — wevtutil communicates with the service via RPC rather than writing to the .evtx file directly.\
Step 6 is the defender's only immediate signal — Windows automatically writes Event ID 1102 ("The audit log was cleared") to the Security log when any log is cleared. This is the canonical detection artifact for this technique, and it's ironic: the very act of covering tracks leaves one footprint.\
Step 7 is the attacker's goal — all events recorded before the wevtutil cl command (logons, process creations, privilege use, lateral movement) are permanently gone from that log channel.\
No cleanup step exists in the atomic test because the damage is irreversible — unlike other tests, there is nothing to undo once the log is wiped.\
