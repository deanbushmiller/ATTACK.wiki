# Lab: The Eleven Tests as Caldera Abilities

This page moves your eleven Atomic tests into Caldera. You stop typing
`Invoke-AtomicTest` on the Windows box. Instead the Caldera server sends each
test to the agent as an ability, and you read the result in the web interface.

Each test below has the same parts: how it loads, a step lab, a rebuilt diagram,
and what to look for. The diagrams use Mermaid, so the wiki renders them and you
can edit them in place.

This page assumes the server is built and a Windows agent has checked in. If the
agent is not connected yet, finish the Windows victim lab first.

---

## How Atomic tests become abilities

The Atomic plugin ships with Caldera. When you enable it, it clones the Red
Canary Atomic Red Team repository and turns each test into a Caldera ability
under its ATT&CK technique.

Three facts shape every lab below.

- Caldera imports the **executor command** as the ability. It does not run the
  Atomic `-GetPrereqs` step. So any test that downloads a helper file as a
  prerequisite needs that file supplied as a Caldera **payload**.
- Files the test references with `$PathToAtomicsFolder` are imported as payloads
  and delivered for you. Other download steps are not.
- Test input values become Caldera **facts**, written as `#{name}`. You set a
  fact instead of answering a prompt.

One more caveat from the plugin authors. A command that spans multiple lines with
a comment line mixed in can get mangled, because the plugin joins lines with
semicolons. Watch the multi-line tests and verify the command after import.

---

## Load status at a glance

| # | Test | Technique | Loads |
|---|------|-----------|-------|
| 1 | Malicious file from AppData | T1204.002 test 5 | Payload delivered |
| 2 | Windows service install | T1543.003 test 2 | Needs payload |
| 3 | Port monitor persistence | T1547.010 test 1 | Needs payload |
| 4 | Hidden admin user | T1564.002 test 3 | Ready |
| 5 | Clear event logs | T1070.001 test 1 | Ready |
| 6 | Browser credential theft | T1555.003 test 16 | Needs payload and setup |
| 7 | Software discovery | T1518 test 2 | Ready |
| 8 | Enable WinRM | T1021.006 test 1 | Ready |
| 9 | Screen capture | T1113 test 8 | Ready, verify command |
| 10 | Ingress tool transfer | T1105 many tests | Many abilities |
| 11 | Exfiltration over FTP | T1020 test 2 | Needs facts and server |

Note on test 5: your wiki also runs T1204.002 test 1, which fails on purpose. The
same failure repeats in Caldera. Note on test 5's clear-logs entry: your wiki
labels it T1685.005. The atomics library files this under **T1070.001**, so that
is the technique to filter on in Caldera.

---

## Part A: Enable the Atomic plugin

Do this once on the server.

1. Open a terminal on the Caldera server VM.
2. Edit the config file.

   ```bash
   sudo nano /opt/caldera/conf/local.yml
   ```

3. Find the `plugins:` list.
4. Add this line to the list.

   ```yaml
   - atomic
   ```

5. Save and exit.
6. Restart Caldera with a build so it imports the abilities.

   ```bash
   sudo systemctl stop caldera
   cd /opt/caldera
   sudo python3 server.py --insecure --build
   ```

The first enable clones a large repository. Give the server internet and enough
memory. If the clone is killed, the cause is low RAM. Raise the VM to 8 GB and
retry.

7. Once it reports the interface is built, stop it with `Ctrl+C`.
8. Start the service again.

   ```bash
   sudo systemctl start caldera
   ```

9. Open the web interface and go to **Abilities**.
10. Filter by a technique ID such as `T1518` to confirm the import worked.

---

## Part B: Build the "ATTACK Lab" adversary

An adversary is an ordered set of abilities. You build one that holds your eleven
tests in tactic order. You run it once and step through the tests.

1. In the web interface, open **Adversaries**.
2. Click **New Profile**.
3. Name it `ATTACK Lab`.
4. Click **Add Ability**.
5. Search by technique ID, for example `T1204.002`.
6. Pick the matching test and add it.
7. Repeat for each test in the table above, in order.
8. Save the profile.

For test 10 you add several download abilities. See that lab for which ones.

---

## Part C: Start a manual operation

Manual mode is the key to teaching. It runs one ability at a time and waits for
you to approve the next. This mirrors running one Atomic test at a time.

1. Open **Operations**.
2. Click **New Operation**.
3. Name it after the class session.
4. Set the adversary to `ATTACK Lab`.
5. Set the group to the group that holds your Windows agent.
6. Set the planner to **atomic** and the mode to **manual**.
7. Start the operation.

The operation now pauses on each ability. Each lab below is one of those pauses.
You approve the link, watch it run, then read the output.

---

## Lab 1: Malicious file from AppData (T1204.002, test 5)

**How it loads.** The batch file is part of the atomics folder, so Caldera
delivers it as a payload. The ability runs ready.

**Steps.**
1. In the operation, find the pending link for `T1204.002`.
2. Approve it.
3. Wait for the status to go green.
4. Read the command output in the link details.
5. On the Windows agent, open `C:\Users\Administrator\AppData\Local\Temp`.
6. Drill into the newest numbered folder.
7. Find the dropped artifact.

**Diagram.**
```mermaid
flowchart TD
  A[Payload: .bat staged in AppData Local Temp] --> B[Test: launch the .bat]
  B --> C[cmd.exe runs the batch script]
  C --> D[Artifact appears under a numbered Temp folder]
```

**Watch for.** The child process under the Office or shell parent, and the file
written in the Temp path.

---

## Lab 2: Windows service install (T1543.003, test 2)

**How it loads.** The test installs and starts a service that points at a binary.
Your wiki notes that the binary arrives from GitHub as a prerequisite. Caldera
does not run that download, so you supply the binary as a payload.

**Supply the payload.**
1. Download the service binary the test expects on a staging machine.
2. In the web interface, open the ability for `T1543.003`.
3. Upload the binary as a payload on that ability.
4. Confirm the command path matches the payload name.

**Steps.**
1. Approve the link for `T1543.003`.
2. Wait for it to finish.
3. On the agent, open the Services console.
4. Confirm the new service exists.
5. Check the registry at `HKLM\SYSTEM\CurrentControlSet\Services`.

**Diagram.**
```mermaid
flowchart TD
  A[Payload: service binary on disk] --> B[sc.exe create writes to Services registry]
  B --> C[sc.exe start]
  C --> D[Service Control Manager spawns the binary as SYSTEM]
  D --> E[Persistence survives reboot]
```

**Watch for.** The service creation event and the SYSTEM-level process.

---

## Lab 3: Port monitor persistence (T1547.010, test 1)

**How it loads.** The registry write is the test. It needs `PortMonitor.dll` on
disk first. Supply the DLL as a payload.

**ARM warning.** On an Apple Silicon host with a Windows 11 ARM victim, an x64
DLL will not load into the ARM64 print spooler. This test is the one most likely
to fail on ARM. Use an Intel victim to see it work.

**Supply the payload.**
1. Obtain the `PortMonitor.dll` the test references.
2. Upload it as a payload on the `T1547.010` ability.

**Steps.**
1. Approve the link for `T1547.010`.
2. Wait for it to finish.
3. On the agent, open the registry at
   `HKLM\SYSTEM\CurrentControlSet\Control\Print\Monitors`.
4. Confirm the new `AtomicRedTeam` subkey and its `Driver` value.
5. Reboot the agent to see the load at startup.

**Diagram.**
```mermaid
flowchart TD
  A[Payload: PortMonitor.dll on disk] --> B[reg add Print Monitors AtomicRedTeam Driver=dll]
  B --> C[Persistence set, nothing runs yet]
  C --> D[On reboot spoolsv.exe loads the DLL as SYSTEM]
```

**Watch for.** The registry write now, and the spooler loading the DLL after
reboot.

---

## Lab 4: Hidden admin user (T1564.002, test 3)

**How it loads.** One command, no payload, no facts. Runs ready.

**Steps.**
1. Approve the link for `T1564.002`.
2. Wait for it to finish.
3. On the agent, run `net user` in PowerShell.
4. Note the account with a trailing space does not show cleanly.
5. Run `Get-LocalUser` and compare.

**Diagram.**
```mermaid
flowchart TD
  A["New-LocalUser 'Administrator ' -NoPassword"] --> B[SAM treats the trailing space as a distinct name]
  B --> C[Account created, hidden from common tools]
  C --> D[Account still works for authentication]
```

**Watch for.** The account creation event, and how enumeration tools drop the
trailing space.

---

## Lab 5: Clear event logs (T1070.001, test 1)

**How it loads.** One command, runs ready. Filter on `T1070.001`, not the label
in your old wiki.

**Steps.**
1. Approve the link for `T1070.001`.
2. Wait for it to finish.
3. On the agent, open Event Viewer.
4. Confirm the System log is cleared.
5. Find the new Event ID 1102 that records the clearing.

**Diagram.**
```mermaid
flowchart TD
  A[wevtutil cl System] --> B[Event Log Service clears the channel over RPC]
  B --> C[Earlier events are gone]
  C --> D[Event ID 1102 is written as the one footprint]
```

**Watch for.** Event ID 1102. It is the canonical detection for this technique.

---

## Lab 6: Browser credential theft (T1555.003, test 16)

**How it loads.** This is the heaviest test. It downloads a collector binary and
stages fake profiles as prerequisites. Supply the binary as a payload. It also
needs a real browser login to read.

**Setup.**
1. On the agent, open Firefox.
2. Log in to your practice site so a credential is saved.
3. Upload the collector binary as a payload on the `T1555.003` ability.

**Steps.**
1. Approve the link for `T1555.003`.
2. Wait for it to finish.
3. Read the command output.
4. Confirm credentials appear in the output.

**Diagram.**
```mermaid
flowchart TD
  A[Payload: collector binary and staged profiles] --> B[Read Chrome and Edge Login Data SQLite]
  B --> C[CryptUnprotectData decrypts in the user context]
  A --> D[Read Firefox key4.db and logins.json via NSS]
  C --> E[Credentials printed to output = exposed]
  D --> E
```

**Watch for.** The read of the browser credential stores, and the decrypt call in
the user context.

---

## Lab 7: Software discovery (T1518, test 2)

**How it loads.** Two registry queries, no payload. Runs ready. The plugin joins
the two lines with a semicolon, which still works. Verify the command after
import.

**Steps.**
1. Approve the link for `T1518`.
2. Wait for it to finish.
3. Read the output list of installed software.

**Diagram.**
```mermaid
flowchart TD
  A[Query HKLM Uninstall for 64-bit apps] --> B[Query Wow6432Node Uninstall for 32-bit apps]
  B --> C[Select name, version, publisher, install date]
  C --> D[Inventory reveals security tools and vulnerable versions]
```

**Watch for.** The registry reads. Nothing is written, so this is quiet.

---

## Lab 8: Enable WinRM (T1021.006, test 1)

**How it loads.** One command, runs ready.

**Steps.**
1. Approve the link for `T1021.006`.
2. Wait for it to finish.
3. On the agent, confirm the WinRM service is running and set to Automatic.
4. Confirm the firewall rule for TCP 5985.

**Diagram.**
```mermaid
flowchart TD
  A[Enable-PSRemoting -Force] --> B[WinRM service set to Automatic start]
  B --> C[Firewall opens inbound TCP 5985]
  C --> D[PowerShell remoting endpoints registered]
  D --> E[Remote command execution now possible]
```

**Watch for.** The service state change and the new firewall rule. Both persist
after the test.

---

## Lab 9: Screen capture (T1113, test 8)

**How it loads.** A multi-line .NET script. It runs ready, but this is a prime
candidate for the line-join issue. Open the ability and confirm the command reads
cleanly before you run it.

**Steps.**
1. Approve the link for `T1113`.
2. Wait for it to finish.
3. On the agent, open `%TEMP%`.
4. Find `T1113.png`.
5. Open it to confirm the screen was captured.

**Diagram.**
```mermaid
flowchart TD
  A[CopyFromScreen across the virtual screen] --> B[GDI BitBlt into a bitmap in memory]
  B --> C[bitmap.Save writes a PNG to TEMP]
  C --> D[PNG staged for exfiltration]
```

**Watch for.** The PNG write. Everything before it stays in memory.

---

## Lab 10: Ingress tool transfer (T1105, many tests)

**How it loads.** This is where Caldera differs most from Atomic. You cannot pass
`-TestNumbers 7,8,11,12,...` as one call. Each Atomic test number becomes its own
ability. You add the ones you want and run them one by one.

**Build it.**
1. In the `ATTACK Lab` adversary, search `T1105`.
2. Add one ability per method you want to teach, such as certutil, bitsadmin,
   PowerShell download, and curl.
3. Give each a clear name so you can tell them apart in the operation.

**Steps.**
1. Approve each `T1105` link in turn.
2. For each, read whether the download succeeded or was blocked.
3. Note which methods your defenses would catch.

**Diagram.**
```mermaid
flowchart TD
  A[Pick a download method: certutil, bitsadmin, IWR, curl] --> B[Fetch a file from a URL]
  B --> C[File written to disk]
  C --> D[Compare which methods succeed and which are blocked]
```

**Watch for.** The difference between methods. That contrast is the whole lesson.

---

## Lab 11: Exfiltration over FTP (T1020, test 2)

**How it loads.** The test takes input values, which become Caldera facts. It also
needs an external FTP server and a file to send. Set the facts and stand up the
server first.

**Setup.**
1. Build a free external FTP server.
2. Create a file to exfiltrate on the agent, such as `C:\temp\sample.txt`.

**Set the facts.**
1. Open the `T1020` ability in the operation.
2. Set the fact for the FTP host to your server.
3. Set the facts for the FTP username and password.

**Steps.**
1. Approve the link for `T1020`.
2. Wait for it to finish.
3. Confirm the file landed on the FTP server.

**Diagram.**
```mermaid
flowchart TD
  A[Prereq: sample file in C:\temp] --> B[Set facts: FTP host, user, password]
  B --> C[PowerShell FTP upload over ftp://]
  C --> D[Default ftp:// is plain, not encrypted - the trick]
  D --> E[File lands on the external FTP server]
```

**Watch for.** The outbound FTP session. Despite the name, the default transfer is
not encrypted. That is the trick question in your wiki.

---

## What changed from your Atomic labs

- You drive from the server, not the Windows box.
- Prerequisite downloads do not run for you. You attach those files as payloads.
- Prompts become facts you set once.
- A batch of test numbers becomes a set of separate abilities.
- Manual mode gives you the same one-at-a-time pace you have today.

---

## Next

With the abilities loaded and the adversary built, the remaining lab is the
Windows victim: install the agent, set up Sysmon and the event views, and connect
it to the server so these eleven labs have a target.
