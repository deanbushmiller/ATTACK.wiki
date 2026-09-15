# Lab 2: Level 2 class

**Order of pages: do [Lab 0](Lab-0v2) first, then [Lab 1](Lab-1v2), then Lab 2.**

> [!IMPORTANT]
> Arm PowerShell before you start. Run the start-of-session command from [Lab 0 step 6](Lab-0v2#6-run-the-start-of-session-command).
> Do it again after every reboot.

Each technique uses the same layout as Lab 1. See [How each technique is laid out](Lab-1v2#how-each-technique-is-laid-out).
Always pull prerequisites first with `Invoke-AtomicTest T####.00# -GetPrereqs`.

---

## [Credential Access](https://attack.mitre.org/tactics/TA0006)
[Credentials from Password Stores](https://attack.mitre.org/techniques/T1555) >
[Credentials from Web Browsers](https://attack.mitre.org/techniques/T1555/003/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1555.003)

> [!NOTE]
> Before you start, open **Firefox** and log in to the site below.
> URL: https://expsec.us/wp-admin
> User: `Atomic`  Password: `atomic`

### Run this

    Invoke-AtomicTest T1555.003 -TestNumbers 16

> What artifact do you see?

<img width="600" height="750" alt="T1555_003_test16_browserstealer" src="https://github.com/user-attachments/assets/e2c78aff-34e6-419a-9b70-baaa703f76e3" />

#### What did we do?

- Steps 1 to 5 are prerequisites, not the test itself. The binary downloads from GitHub, and fake credential files stage into the browser profile paths. This mimics an attacker who already has access and is harvesting saved credentials.
- Step 7 targets the Chrome and Edge SQLite Login Data database. It runs `SELECT action_url, username_value, password_value FROM logins`.
- Step 8 is the decryption moment. Chrome encrypts passwords with the Windows `CryptUnprotectData` API, tied to the logged-in user. The stealer calls this API in-process, so it only works while running as that user. BrowserCollector exploits this by running in the victim's context.
- Step 10 shows the Firefox path. Firefox uses `key4.db` plus `logins.json` with NSS encryption. BrowserCollector handles it separately.
- There is no cleanup for the output. The test removes the binary and staged files, but any credentials printed to the screen are already exposed.

---

## [Discovery](https://attack.mitre.org/tactics/TA0007)
[Software Discovery](https://attack.mitre.org/techniques/T1518/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1518)

### Run this

    Invoke-AtomicTest T1518 -TestNumbers 2

> What artifact do you see?

<img width="600" height="900" alt="T1518_test2_applications_installed_v4" src="https://github.com/user-attachments/assets/61fb2535-227a-484f-9f19-8e1fa7d16faf" />

#### What did we do?

- The whole test is two PowerShell one-liners with no prerequisites. Nothing downloads and no elevation is needed. It is one of the lowest-footprint discovery techniques.
- Steps 2 and 4 query two registry hives for completeness. The first, `HKLM:\SOFTWARE\...\Uninstall`, covers 64-bit apps. The second, `HKLM:\Software\Wow6432Node\...\Uninstall`, covers 32-bit apps under WOW64. Skipping the second hive misses a lot of software.
- Step 6 uses `Select-Object` to pull four fields: DisplayName, DisplayVersion, Publisher, and InstallDate. `Format-Table -Autosize` renders them cleanly. A real attacker script does the same.
- Steps 7 to 9 are the goal. The inventory finds security tools to evade, vulnerable versions to exploit, and deployment tools like SCCM or PDQ to abuse for lateral movement.
- There is no cleanup. The test only reads. It changes nothing.

---

## [Lateral Movement](https://attack.mitre.org/tactics/TA0008)
[Remote Services](https://attack.mitre.org/techniques/T1021) >
[Windows Remote Management](https://attack.mitre.org/techniques/T1021/006/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1021.006)

### Run this

    Invoke-AtomicTest T1021.006 -TestNumbers 1

> What artifact do you see?

<img width="600" height="900" alt="T1021_006_test1_enable_winrm_v2" src="https://github.com/user-attachments/assets/33ce1b23-2f94-4054-9652-77c4b673e22d" />

#### What did we do?

- The whole test is one command: `Enable-PSRemoting -Force`. It triggers a cascade of OS changes shown in steps 3 to 7.
- Step 3 shows the Service Control Manager setting the WinRM service to Automatic start. It now survives reboots. That is a persistence side effect.
- Step 5 is the network exposure. A Windows Firewall inbound rule opens TCP port 5985 (HTTP) from any source. Port 5986 is used if HTTPS is configured.
- Step 6 registers the PowerShell remoting endpoints: Microsoft.PowerShell, Microsoft.PowerShell32, and a version-specific one. Remoting tools connect to these.
- Steps 8 to 9 are follow-on capability, not part of the test. Any host with valid credentials can now run commands on the victim via Invoke-Command, Evil-WinRM, or the winrm CLI.
- There is no cleanup in test 1. WinRM stays enabled after the test.

---

## [Collection](https://attack.mitre.org/tactics/TA0009)
[Screen Capture](https://attack.mitre.org/techniques/T1113/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1113)

### Run this

    Invoke-AtomicTest T1113 -TestNumbers 8

> What artifact do you see?

<img width="600" height="900" alt="T1113_test8_copyfromscreen" src="https://github.com/user-attachments/assets/48055143-afa4-49bc-88d5-90ba264d5e96" />

#### What did we do?

- No downloads, no external tools, no elevation. The test uses built-in .NET APIs on every Windows machine. It is very low friction.
- The middle lane is the .NET and GDI API, not a network path or registry. The work stays between PowerShell, the .NET runtime, and the Windows GDI subsystem.
- Step 3 uses `SystemInformation.VirtualScreen`, not just the primary screen. It captures across all monitors, so the attacker sees everything.
- Steps 4 to 7 are the in-memory chain. A bitmap buffer is allocated, a Graphics context is created, and `CopyFromScreen` fires a GDI BitBlt call to read the framebuffer into the bitmap. No window handles or UI are needed.
- Step 8 is the only disk write. `bitmap.Save()` writes a PNG to `$env:TEMP\T1113.png`. Everything before this stays in memory.
- Step 9 is the goal. The PNG is staged for exfiltration over whatever channel the attacker already has.
- Cleanup deletes the PNG, but nothing removes the event log entries for the PowerShell run.

---

## [Command and Control](https://attack.mitre.org/tactics/TA0011)
[Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1105)

### Run this

    Invoke-AtomicTest T1105 -TestNumbers 7,8,11,12,17,25,30,33,34,35,36

> Read the PowerShell output. Which tests succeed and which fail?
> Which of these would go undetected in your environment?
> What artifact do you see?

#### What did we do?

Work it out from the output. No hints for this one.

---

## [Exfiltration](https://attack.mitre.org/tactics/TA0010)
[Automated Exfiltration](https://attack.mitre.org/techniques/T1020/)

[Atomic Test](https://www.atomicredteam.io/docs/atomics/T1020)

> [!NOTE]
> Before you start, do two things.
> 1. Build an external [free FTP server](https://sftpcloud.io/tools/free-ftp-server).
> 2. Create a file to exfiltrate.

### Run this

    Invoke-AtomicTest T1020 -TestNumbers 2 -PromptForInputArgs

> What artifact do you see? (Trick question.)

<img width="600" height="900" alt="T1020_test2_exfiltration_encrypted_ftp" src="https://github.com/user-attachments/assets/c0a777fe-b964-4c25-b601-043fd53f5a5d" />

#### What did we do?

- The middle lane is the network and FTP server. This is the first test here where traffic leaves for an external destination. Earlier tests stayed local.
- Step 2 writes a plaintext sample file to `C:\temp\` with `Set-Content`. A real attack would send real collected data.
- Step 4 uses `Get-Credential` interactively, so you supply credentials at runtime. A real attacker would inject them non-interactively for automation.
- Steps 6 to 7 are the FTP session. Despite the name "encrypted FTP," the default `ftp://` URL uses plain FTP, not FTPS or SFTP. The "encrypted" label reflects the technique category, not the default parameters. That is the trick.
- Step 8 is the payoff. The file lands on the attacker's FTP server outside the victim network.
- Step 9 cleanup removes only the local staging file. The copy on the FTP server stays. No network logs are cleaned.
