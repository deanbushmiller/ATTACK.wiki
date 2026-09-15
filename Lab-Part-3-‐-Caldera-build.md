# You need to download the iso before anything else
**Official Canonical Releases (Current Point Release)**

* **Release Page:** [[releases.ubuntu.com/jammy](https://releases.ubuntu.com/jammy/)](https://releases.ubuntu.com/jammy/)
* **Direct ISO Download:** [[ubuntu-22.04.5-live-server-amd64.iso](https://www.google.com/search?q=https://releases.ubuntu.com/22.04.5/ubuntu-22.04.5-live-server-amd64.iso)](https://www.google.com/search?q=https://releases.ubuntu.com/22.04.5/ubuntu-22.04.5-live-server-amd64.iso)
* **BitTorrent File:** [[ubuntu-22.04.5-live-server-amd64.iso.torrent](https://www.google.com/search?q=https://releases.ubuntu.com/22.04.5/ubuntu-22.04.5-live-server-amd64.iso.torrent)](https://www.google.com/search?q=https://releases.ubuntu.com/22.04.5/ubuntu-22.04.5-live-server-amd64.iso.torrent)

**Official Canonical Old Releases Archive (Exact Base 22.04.0 Release)**

* **Archive Directory:** [[old-releases.ubuntu.com/releases/22.04](https://old-releases.ubuntu.com/releases/22.04/)](https://old-releases.ubuntu.com/releases/22.04/)
* **Direct ISO Download:** [[ubuntu-22.04-live-server-amd64.iso](https://www.google.com/search?q=https://old-releases.ubuntu.com/releases/22.04/ubuntu-22.04-live-server-amd64.iso)](https://www.google.com/search?q=https://old-releases.ubuntu.com/releases/22.04/ubuntu-22.04-live-server-amd64.iso)

**Official Canonical CD Image Server**

* **CDImage Mirror:** [[cdimage.ubuntu.com/ubuntu/releases/jammy/release](https://cdimage.ubuntu.com/ubuntu/releases/jammy/release/)](https://cdimage.ubuntu.com/ubuntu/releases/jammy/release/)

**Verified Academic & Institutional Mirrors**

* **Stanford CS Mirror:** [[ftp.cs.stanford.edu/iso/](http://ftp.cs.stanford.edu/iso/)](http://ftp.cs.stanford.edu/iso/)

# Lab: Download and Install the Caldera Server VM (VMware)

This page installs the Caldera server from a prebuilt VMware VM. You download two
things, drop one file in place, and power on. The VM installs Ubuntu and Caldera
on its own and boots to a running server.

Use this page if you have VMware Workstation or VMware Fusion. A separate page
covers VirtualBox.

---

## What you download

You need two downloads.

1. The Caldera server VM package. [unZip me](https://github.com/deanbushmiller/ATTACK/blob/main/lab-machine-build.zip)  It
   holds the VM files.
2. The official Ubuntu Server 22.04 LTS ISO.
   - Link: https://releases.ubuntu.com/22.04/
   - or above other options
   - Pick the file named `ubuntu-22.04-live-server-amd64.iso`.

Use 22.04. The build targets it.

---

## What is in the VM package

The package folder holds three files.

- `caldera-server.vmx` — the VM configuration.
- `caldera-server.vmdk` — the empty 30 GB virtual disk.
- `seed.iso` — the answer disk that installs the system with no typing.

You add one more file in the next step.

---

## Host requirements

Confirm your laptop before you start.

- 16 GB RAM or more.
- 4 CPU cores or more.
- 100 GB free disk.
- Hardware virtualization on in the firmware. This is Intel VT-x or AMD-V.
- VMware Workstation on Windows or Linux, or VMware Fusion on Mac.

On a Windows host, Hyper-V and Memory Integrity can block VMware. If the VM will
not start, turn off Memory Integrity and the Hyper-V feature, then reboot.

---

## Step 1: Place the Ubuntu ISO

The VM expects the ISO in the same folder under an exact name.

1. Open the VM package folder.
2. Copy the Ubuntu ISO you downloaded into this folder.
3. Rename it to exactly this:

   ```
   ubuntu-22.04-live-server-amd64.iso
   ```

The folder now holds four files: the three from the package plus the ISO.

---

## Step 2: Open the VM in VMware

1. Open VMware Workstation or Fusion.
2. Choose **Open a Virtual Machine**.
3. Select `caldera-server.vmx`.
4. The VM named `caldera-server` appears in your library.

Do not power on yet. Read Step 3 first so you catch the boot menu.

---

## Step 3: Power on and start the autoinstall

The VM boots the Ubuntu ISO. You add one word at the boot menu to make the
install run unattended.

1. Select the VM and click **Power On**.
2. Click inside the VM window so it catches your keys.
3. When the black **GRUB** menu appears, press `e`.
4. Find the line that starts with `linux`.
5. Move to the end of that line.
6. Add a space and the word `autoinstall`.
7. Press `Ctrl` and `X` to boot.

You have a few seconds at the menu. If you miss it, reset the VM and try again.

---

## What happens next

You do not touch anything from here.

1. The installer wipes the VM disk and installs Ubuntu with no prompts. This
   takes about five to ten minutes. The VM reboots itself.
2. On the first boot, a script installs the dependencies, clones Caldera, and
   builds the web interface. This takes about ten to twenty minutes and depends
   on your internet speed.
3. A service then starts Caldera on port 8888.

---

## Step 4: Confirm it is running

Log in at the VM console with the default account.

- Username: `student`
- Password: `student`

Watch the setup log until it reports success.

```bash
tail -f /var/log/caldera-setup.log
```

Check the service and read the server address.

```bash
systemctl status caldera
ip a
```

Note the address on the `192.168` network. That is your **server IP**.

---

## Step 5: Log in to Caldera

1. Open Chrome or Firefox on your host laptop.
2. Go to `http://<server-ip>:8888`.
3. Log in with `red` / `admin`.

You now have a running Caldera server.

---

## After the install

- You can disconnect both CD drives. The VM boots from its disk.
- Take a VM snapshot. You can roll back if a later lab breaks the server.

---

## Troubleshooting

- **The VM will not power on.** Turn on hardware virtualization in the host
  firmware. On Windows, turn off Memory Integrity and Hyper-V.
- **VMware complains about the disk.** Remove the existing disk from the VM
  settings, then add a new 30 GB SATA disk in its place. Keep the rest as is.
- **The installer asked me questions.** You missed the `autoinstall` word at the
  boot menu. Reset the VM and repeat Step 3.
- **Caldera does not answer on 8888.** The first-boot build may still be running.
  Wait, then read `/var/log/caldera-setup.log` for the finish line.
- **I cannot reach the web page.** Confirm you used the `192.168` server IP and
  that the host and VM share the NAT network.

---

## Change the default password

The password is set by the answer disk. To change it you edit the answer file and
rebuild `seed.iso`. That process is on the automated-install reference page. For
this lab the defaults are fine on a private network.

---

## Security reminders

- Keep the VM on the private lab network.
- Do not forward port 8888 to the public internet.
- The `red` / `admin` login is public knowledge. It is fine for a closed lab and
  nowhere else.

---

## Next

The server is ready. The next lab builds the Windows victim, deploys the agent,
and loads your eleven tests as Caldera abilities.
