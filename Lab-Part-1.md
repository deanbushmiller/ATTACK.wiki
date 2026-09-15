# Lab 1: Level 1 class

**Order of pages: do [Lab 0](Lab Part 0) first, then Lab 1, then [Lab 2](Lab Part 2).**

> [!IMPORTANT]
> Arm PowerShell before you start. Run the start-of-session command from [Lab 0 step 6](Lab-0v2#6-run-the-start-of-session-command).
> Do it again after every reboot.

---

## How each technique is laid out

Every technique below follows the same pattern.

1. **Tactic and technique.** Links to MITRE ATT&CK and the atomic test.
2. **Run this.** The command to paste into PowerShell.
3. **Question.** What to look for before you read on.
4. **Diagram.** A picture of the steps.
5. **What did we do?** A plain walkthrough.

The up arrow recalls your last command. It is your friend.

## Get prerequisites first

Always pull prerequisites before you run a test. Use the first form by default.
Use the second form only when a test needs a specific test number's prereqs.

    Invoke-AtomicTest T####.00# -GetPrereqs
    Invoke-AtomicTest T####.00# -TestNumbers # -GetPrereqs

Then execute.

    Invoke-AtomicTest T####.00# -TestNumbers #

---

## [Execution](https://attack.mitre.org/tactics/TA0002)
[User Execution](https://attack.mitre.org/techniques/T1204) >
[Malicious File](https://attack.mitre.org/techniques/T1204/002/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1204.002#atomic-test-5-office-launching-bat-file-from-appdata)

### Run this

    Invoke-AtomicTest T1204.002 -TestNumbers 1

> Why did it fail? What can you do about it?

### Then run this

    Invoke-AtomicTest T1204.002 -TestNumbers 5

> Go to C:\Users\Administrator\AppData\Local\Temp\
> Drill down into the numbered directory.
> What artifact do you see?

<img width="600" height="700" alt="atomic_test5_no_cleanup" src="https://github.com/user-attachments/assets/5b7e41ff-80de-486a-844c-c46934f4f9d7" />

#### What did we do?

- Test 1 mimics Office launching a batch file from AppData. Read the output to see why it fails on this machine.
- Test 5 drops a `.bat` file into a numbered subfolder under the temp path.
- The test has no cleanup step, so the batch file stays on disk.
- That leftover file is the artifact you go find in File Explorer.

---

## [Persistence](https://attack.mitre.org/tactics/TA0003)
[Create or Modify System Process](https://attack.mitre.org/techniques/T1543) >
[Windows Service](https://attack.mitre.org/techniques/T1543/003/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1543.003/)

### Run this

    Invoke-AtomicTest T1543.003 -TestNumbers 2

> What artifact do you see?

<img width="600" height="750" alt="T1543_003_test2_service_install_cmd" src="https://github.com/user-attachments/assets/c445c0d9-8b33-4fe7-8870-00899a4717d5" />

#### What did we do?

- Steps 1 to 4 are the pre-test delivery phase. The binary is pulled from GitHub with Invoke-WebRequest as a prerequisite.
- Steps 5 to 6 are the `sc.exe create` half. This writes the service config into the registry under `HKLM\SYSTEM\CurrentControlSet\Services\`. That gives the service persistence across reboots.
- Steps 7 to 8 are the `sc.exe start` half. The Service Control Manager reads the registry entry and spawns the binary as a new process.
- Step 9 is the payoff. Services run under SYSTEM no matter who created them, so the attacker gains the highest local privilege on the machine.

---

## [Privilege Escalation](https://attack.mitre.org/tactics/TA0004)
[Boot or Logon Autostart Execution](https://attack.mitre.org/techniques/T1547) >
[Port Monitors](https://attack.mitre.org/techniques/T1547/010/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1547.010)

### Run this

    Invoke-AtomicTest T1547.010 -TestNumbers 1

> What artifact do you see?

<img width="600" height="750" alt="T1547_010_test1_port_monitor_persistence" src="https://github.com/user-attachments/assets/e0e5aa9e-a4a7-49a4-9856-8dbff24c33da" />

#### What did we do?

- Steps 1 to 2 are the delivery phase. The malicious `PortMonitor.dll` must be on disk before the test runs. In a real attack it arrives via a dropper or prior access.
- Steps 3 to 4 are the whole test. One `reg add` command writes a new `AtomicRedTeam` subkey under `HKLM\SYSTEM\CurrentControlSet\Control\Print\Monitors` with a `Driver` value pointing to the DLL.
- Steps 5 to 6 show why it is stealthy. Nothing happens right away. The payload only fires on the next reboot, so it is hard to link to the registry write.
- Steps 7 to 9 show the boot-time chain. `spoolsv.exe`, the Print Spooler, reads every subkey under `Print\Monitors` at startup and loads their `Driver` DLLs. The DLL inherits the spooler's SYSTEM privileges.

---

## [Stealth](https://attack.mitre.org/tactics/TA0005)
[Hide Artifacts](https://attack.mitre.org/techniques/T1564) >
[Hidden Users](https://attack.mitre.org/techniques/T1564/002/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1564#atomic-test-3---create-an-administrator--user-with-a-space-on-the-end)

### Run this

    Invoke-AtomicTest T1564.002 -TestNumbers 3

> What artifact do you see?

<img width="600" height="750" alt="T1564_test3_administrator_space_user" src="https://github.com/user-attachments/assets/e67f28a6-00bb-4068-92a9-cacbf0827c7a" />

#### What did we do?

- The whole test is one command: `New-LocalUser -Name "Administrator " -NoPassword`. The diagram fills in the real-world context.
- Steps 3 to 4 hold the trick. Windows SAM treats `"Administrator "` with a trailing space as a different name from `Administrator`, so it creates the account. The space is invisible to most tools.
- Step 6 is the evasion payoff. Tools like `net user`, `Get-LocalUser`, and the Users control panel strip or fail to match the trailing space. The account hides from casual review.
- Steps 7 to 8 show why defenders care. The account authenticates fine even though audit queries miss it. That gives durable, low-visibility persistence.
- `-NoPassword` means the account works right away, with no credential to crack.

---

## [Defense Impairment](https://attack.mitre.org/tactics/TA0112)
[Disable or Modify Tools](https://attack.mitre.org/techniques/T1685) >
[Clear Windows Event Logs](https://attack.mitre.org/techniques/T1685/005/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1685.005)

### Run this

    Invoke-AtomicTest T1685.005 -TestNumbers 1

> What artifact do you see?

<img width="600" height="700" alt="T1685_005_test1_clear_logs" src="https://github.com/user-attachments/assets/ac34d90b-71e5-4247-8678-99e42efd903a" />

#### What did we do?

- The whole test is one command: `wevtutil cl System`. The diagram fills in the context.
- The middle lane is the Windows Event Log Service, not a network path. `wevtutil` talks to the service over RPC. It does not touch the `.evtx` file directly.
- Step 6 is the defender's only immediate signal. Windows writes Event ID 1102, "The audit log was cleared," to the Security log. That is the canonical detection for this technique. The act of hiding leaves one footprint.
- Step 7 is the attacker's goal. Every event before the clear command is gone from that log channel. That includes logons, process creations, privilege use, and lateral movement.
- There is no cleanup step. The damage cannot be undone once the log is wiped.
