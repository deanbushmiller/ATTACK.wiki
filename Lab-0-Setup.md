# Lab 0: Setup

**Order of pages: do Lab 0 first, then [Lab Part 1](Lab Part 1), then [Lab Part 2](Lab Part 2).**

> [!WARNING]
> The class image has no license. It reboots after one hour of run time.
> A reboot closes every window. You must reopen and re-arm PowerShell after each one.
> See [After every reboot](#after-every-reboot) below.

---

## Normal lab setup

Use these steps with my image. Do them in order.

### 1. Open this wiki page on the lab machine
Use Chrome or Firefox on the Windows 2012 R2 machine.

### 2. Open File Explorer to the temp folder
Paste this path into the address bar.

    C:\Users\Administrator\AppData\Local\Temp

### 3. Open Notepad and save a scratch file to the desktop
Keep your commands here so you can copy and paste them all lab.

### 4. Open PowerShell as administrator
Right-click PowerShell and choose **Run as administrator**.
This one step is where most labs break. Do it every time you open PowerShell.

### 5. Run the once-per-machine commands
Run these two commands the first time you use a fresh machine or image.

Set the security protocol.

    [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

Install Atomic Red Team. This line wraps. `-Force` reinstalls if needed.

    IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing); Install-AtomicRedTeam -getAtomics -Force

### 6. Run the start-of-session command
Run this at the start of every PowerShell session, including after each reboot.
It turns error text yellow and loads the Atomic module.

    $Host.PrivateData.ErrorForegroundColor = 'Yellow'; if ($?) {Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force}

> [!TIP]
> If you get an error on restart, press the up arrow and run it a second time.

---

## After every reboot

The image reboots hourly and closes all windows. Run this checklist each time.

- [ ] Open PowerShell as administrator
- [ ] Run the start-of-session command from step 6
- [ ] Reopen your five lab windows (see below)

---

## Window layout

You juggle five windows during labs.

- Event Viewer
- PowerShell
- File Explorer
- Notepad, for copy and paste
- Excel, for reviewing atomic logs

I set them up as overlapping windows.

<img width="1721" height="965" alt="layout-attack-lab" src="https://github.com/user-attachments/assets/f5f47e0b-3f0c-4c9f-90aa-9a81ee8d459e" />

---

## Special cases

Skip this section unless it applies to you.

### Arrived here from a 2012 R2 with IE lockdown
Use these steps to get a working browser.

1. Open PowerShell as administrator.
2. Fix the red error color.

        $Host.PrivateData.ErrorForegroundColor = 'Yellow'

3. Open this URL in the browser and add the exception if needed.

        https://ftp.mozilla.org/pub/firefox/releases/52.9.0esr/win64/en-US/Firefox%20Setup%2052.9.0esr.exe

4. Run the downloaded file to install Firefox.

### Build Windows 2012 R2 instead of using my image
Cut and paste is easier, so open this GitHub page inside the Windows machine.

1. Use Chrome or Firefox.
2. Go to github.com/deanbushmiller/ATTACK.
3. Click **Code**, then **Download ZIP**.
4. Open the Downloads folder in File Explorer.
5. Right-click **ATTACK-main.zip** and choose **Extract All**.
6. Click **Extract** to the default location.

---

## Extras

Set these up only when a lab calls for them.

### PuTTY keys for T1552.002 test 2
1. Open https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
2. Download the 64-bit x86 MSI installer.
3. Open PowerShell and type `puttygen.exe`.
4. Choose **RSA** and click **Generate**.
5. Wiggle the mouse to build entropy.
6. Set no passphrase. You are playing a careless user.
7. Save and download both keys.

### PGP keys
Download a key set locally, or use the keys inside ATTACK-main.zip from the build step.

- Build keys at https://pgptool.org/
- Pull dead keys for a key ring from https://keyserver.ubuntu.com/

### Sysmon config file
1. Find `test-sysmon-config.xml` in the GitHub download under `\Lab-sysmon`.
2. Copy the file to `C:\Windows\Sysmon\`.

### Install Sysmon
1. Get Sysmon from https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon
   Old version: https://web.archive.org/web/20230227175432/https://download.sysinternals.com/files/Sysmon.zip
2. Read what Sysmon does.
3. Open a command prompt as administrator.
4. Change to the download folder.

        cd C:\Users\Administrator\Download

5. Copy the files into place.

        copy Sysmon\*.* C:\Windows\

6. Install Sysmon with the config file.

        C:\Windows\Sysmon\sysmon -accepteula -i C:\Windows\Sysmon\test-sysmon-config.xml

### Confirm Sysmon is running
1. Open PowerShell as administrator.
2. Check the service.

        get-service -Name Sysmon

In production you would set recovery actions for failure. You might even shut down if someone tampers with the service.

### Add a Sysmon custom view in Event Viewer
1. Open Event Viewer.
2. Right-click **Custom Views** and choose **Create Custom View**.
3. Select the **By log** radio button.
4. Open the **Event Logs** dropdown.
5. Expand **Applications and Services**, then **Microsoft**, then **Windows**.
6. Check **Sysmon**.
7. Click outside the dropdown to close it.
8. Confirm the log reads **Microsoft-Windows-Sysmon/Operational**.
9. Click **OK**.
10. Name the view **Sysmon** and click **OK**.

### Sysmon modular rules
1. Download and unzip https://github.com/olafhartong/sysmon-modular
2. Watch https://www.youtube.com/watch?v=Cx_zrM8Hu7Y (20 minutes)
