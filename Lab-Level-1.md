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

## [Credential Access](https://attack.mitre.org/tactics/TA0006)
[Credentials from Password Stores](https://attack.mitre.org/techniques/T1555)
[Credentials from Web Browsers](https://attack.mitre.org/techniques/T1555/003/)

[Atomic Test]( )
### BEFORE START you must use FIREFOX & login to website use:
> https://expsec.us/wp-admin
> USER:pass Atomic:atomic

### Copy to powershell
    Invoke-AtomicTest T1555.003 -TestNumbers 16
> What artifact do you see?

#### What did we do?
***
<img width="600" height="750" alt="T1555_003_test16_browserstealer" src="https://github.com/user-attachments/assets/e2c78aff-34e6-419a-9b70-baaa703f76e3" />

#### Notes:
Steps 1–5 are all prerequisites, not the actual test commands. The binary must be downloaded from GitHub and fake credential files must be staged in the correct browser profile paths before the stealer runs — this simulates a realistic post-compromise scenario where the attacker already has access and is harvesting stored credentials.\
Step 7 targets Chrome and Edge's SQLite Login Data database, running a SELECT action_url, username_value, password_value FROM logins query against it.\
Step 8 is the decryption key moment — Chrome encrypts stored passwords using the Windows CryptUnprotectData API, which ties decryption to the currently logged-in user's session. The stealer calls this API in-process, meaning it only works while running as that user — a deliberate design that BrowserCollector exploits by running in the victim's user context.\
Step 10 shows the Firefox parallel path — Firefox uses a different credential format (key4.db + logins.json with NSS-based encryption), which BrowserCollector handles separately.\
No cleanup exists for the credential output itself — the test cleans up the binary and staged files, but any credentials printed to stdout during the run are not "un-harvested."\

## [Discovery](https://attack.mitre.org/tactics/TA0007)
[Software Discovery](https://attack.mitre.org/techniques/T1518/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1518)

### Copy to powershell
    Invoke-AtomicTest T1518 -TestNumbers 2

> What artifact do you see?

#### What did we do?
***
<img width="600" height="900" alt="T1518_test2_applications_installed_v4" src="https://github.com/user-attachments/assets/61fb2535-227a-484f-9f19-8e1fa7d16faf" />


#### Notes:
> The entire atomic test is two PowerShell one-liners with no prerequisites — no files downloaded, no elevation required. It is one of the lowest-noise, lowest-footprint discovery techniques in the library.\
Steps 2 and 4 query two separate registry hives for completeness. The first (HKLM:\SOFTWARE\...\Uninstall) covers 64-bit applications. The second (HKLM:\Software\Wow6432Node\...\Uninstall) covers 32-bit applications running under the WOW64 compatibility layer. Skipping the second hive would miss a large portion of installed software on most enterprise machines.\
Step 6 uses Select-Object to extract only four fields — DisplayName, DisplayVersion, Publisher, and InstallDate — and Format-Table -Autosize to render them cleanly to stdout. This is exactly what a real attacker script would do to keep output readable.\
Steps 7–9 represent the real attacker goal: the inventory is used to identify security tools to evade (AV, EDR, SIEM agents), vulnerable software versions to exploit for privilege escalation, and software deployment tools (SCCM, PDQ, etc.) that could be abused for lateral movement.\
There is no cleanup because the test makes no changes to the system — it is purely read-only reconnaissance.\

## [Lateral Movement](https://attack.mitre.org/tactics/TA0008)
[Remote Services](https://attack.mitre.org/techniques/T1021)
[Windows Remote Management](https://attack.mitre.org/techniques/T1021/006/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1021.006)

### Copy to powershell
    Invoke-AtomicTest T1021.006 -TestNumbers 1

> What artifact do you see?

#### What did we do?
***

<img width="600" height="900" alt="T1021_006_test1_enable_winrm_v2" src="https://github.com/user-attachments/assets/33ce1b23-2f94-4054-9652-77c4b673e22d" />

#### Notes:
> The entire atomic test is a single command — Enable-PSRemoting -Force — but it triggers a cascade of OS-level changes, all reflected in Steps 3–7.\
Step 3 shows the Service Control Manager setting the WinRM service to Automatic start mode, meaning it will now survive reboots — a persistence side-effect of the test.\
Step 5 is the network exposure moment — a Windows Firewall inbound rule is created allowing traffic on TCP port 5985 (HTTP) from any source. Port 5986 is used if HTTPS is configured.\
Step 6 registers the PowerShell remoting session configuration endpoints (Microsoft.PowerShell, Microsoft.PowerShell32, and a version-specific endpoint), which are what Invoke-Command and other remoting tools connect to.\
Steps 8–9 are not part of this atomic test but represent the immediate follow-on capability the attacker has unlocked — any host with valid credentials can now run arbitrary commands on the victim as the logged-on user via Invoke-Command, Evil-WinRM, or the winrm CLI.\
No cleanup step is defined in Test #1, meaning WinRM remains enabled after the test runs.\

## [Collection](https://attack.mitre.org/tactics/TA0009)
[Screen Capture](https://attack.mitre.org/techniques/T1113/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1113)

### Copy to powershell
    Invoke-AtomicTest T1113 -TestNumbers 8

> What artifact do you see?

#### What did we do?
***
<img width="3=600" height="900" alt="T1113_test8_copyfromscreen" src="https://github.com/user-attachments/assets/48055143-afa4-49bc-88d5-90ba264d5e96" />


#### Notes:
No downloads, no external tools, no elevation required — this test is entirely built on built-in .NET APIs available on every Windows machine. It is one of the lowest-friction screen capture techniques in the library.\
The middle lane is .NET / GDI API rather than a network path or registry, since the entire interaction is between PowerShell, the .NET runtime, and the Windows GDI subsystem.\
Step 3 uses SystemInformation.VirtualScreen rather than just the primary screen bounds, meaning it captures across all monitors in a multi-monitor setup — an important detail for an attacker wanting complete visibility.\
Steps 4–7 show the in-memory chain: bitmap buffer allocated → Graphics context created → CopyFromScreen fires a GDI BitBlt call to read the framebuffer directly into the bitmap object. No window handles or UI interaction are needed.\
Step 8 is the only disk write — bitmap.Save() writes a PNG to $env:TEMP\T1113.png. Until this point everything stays in memory.\
Step 9 reflects the real attacker goal: the PNG is staged for exfiltration via whatever channel the attacker already has (C2, cloud upload, SMB share, etc.).
Cleanup deletes the PNG file, but nothing in the test removes any event log entries recording the PowerShell execution.\

## [Command and Control](https://attack.mitre.org/tactics/TA0011)
[Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1105)

### Copy to powershell
    Invoke-AtomicTest T1105 -TestNumbers 7,8,11,12,17,25,30,33,34,35,36
> It is up to you to determine which of these tests, succeeds and fails by reading the output in the power shell.
> Which of these would go undetected in your environment?
> What artifact do you see?

#### What did we do?
no hints here

#### Notes:

## [Exfiltration](https://attack.mitre.org/tactics/TA0010)
[Automated Exfiltration](https://attack.mitre.org/techniques/T1020/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1020)

### You must build an external tool [Free FTP server](https://sftpcloud.io/tools/free-ftp-server)
### You must also create a file to exfiltrate
### Copy to powershell
    Invoke-AtomicTest T1020 -TestNumbers 2 -PromptForInputArgs

> What artifact do you see? (Trick Question)

#### What did we do?
***

<img width="600" height="900" alt="T1020_test2_exfiltration_encrypted_ftp" src="https://github.com/user-attachments/assets/c0a777fe-b964-4c25-b601-043fd53f5a5d" />

#### Notes:
> The middle lane is "Network / FTP server" since this is the first test in this series where actual network traffic crosses to an external destination — unlike previous tests that were entirely local.\
Step 2 writes a plaintext sample file ("Sample data for exfiltration test") to C:\temp\ using Set-Content. In a real attack this would be replaced with actual collected data.\
Step 4 uses Get-Credential interactively — meaning the tester must supply credentials at runtime. A real attacker would hardcode or inject these non-interactively to support automation.\
Steps 6–7 show the FTP session lifecycle. Despite the test name saying "encrypted FTP", the default ftp:// URL in the test uses plain FTP, not FTPS (ftps://) or SFTP. The "encrypted" label in the test name reflects the intent of the technique category rather than what the default parameters actually do.\
Step 8 is the attacker payoff — the file lands on the attacker-controlled FTP server outside the victim network, completing the exfiltration.\
Step 9 (cleanup) removes only the local staging file. It does not delete the copy already sitting on the FTP server, and it leaves no trace cleanup of any network logs or firewall entries.\

