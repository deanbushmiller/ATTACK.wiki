The MCP is what I really  want but it does not run on certain machines and it is relatively new. We want automation but not yet.
# Lab: Build the Caldera Server

This lab builds the Caldera server on a small Ubuntu Linux VM. The server is the
brain of the lab. It holds the plugins, the abilities, and the web interface.
The Windows victim runs only an agent and connects back to this server.

Follow one path for your hypervisor. Use **Part A1** for VMware. Use **Part A2**
for VirtualBox. Parts B through E are the same for everyone.

---

## Read these first

Skim these before you build. You do not need to memorize them. They explain what
each step is doing.

- Caldera project home: https://caldera.apache.org/
- Caldera source and README: https://github.com/apache/caldera
- Caldera documentation: https://caldera.readthedocs.io/en/latest/
- Install guide: https://caldera.readthedocs.io/en/latest/Installing-Caldera.html
- Getting started and first operation: https://caldera.readthedocs.io/en/latest/Getting-started.html
- Sandcat agent plugin: https://github.com/mitre/sandcat
- Ubuntu Server download: https://ubuntu.com/download/server
- VMware Workstation or Fusion docs: https://docs.vmware.com/
- VirtualBox manual: https://www.virtualbox.org/manual/

Security note from the Caldera team: run the server on a private lab network.
Do not expose it to the public internet. This lab keeps it private by design.

---

## Before you start

Confirm your host laptop meets the floor.

- 16 GB RAM or more
- 4 CPU cores or more
- 100 GB free disk

Download two things.

1. Your hypervisor: VMware Workstation, VMware Fusion, or VirtualBox.
2. The Ubuntu Server 22.04 LTS ISO from the link above.

You will build a second VM, the Windows victim, in a later lab. This lab builds
only the server.

---

## Part A1: Create the VM in VMware

Use this part for VMware Workstation on Windows or VMware Fusion on Mac.

1. Open VMware and choose **Create a New Virtual Machine**.
2. Select the Ubuntu Server 22.04 ISO you downloaded.
3. Name the VM `caldera-server`.
4. Set memory to 4096 MB.
5. Set processors to 2.
6. Set disk size to 30 GB.
7. Open the VM settings before you power on.
8. Set the **Network Adapter** to **NAT**.
9. Save the settings.
10. Power on the VM.

VMware NAT gives the server internet access for the install. It also lets the
Windows victim reach the server later. One adapter covers both needs.

Skip Part A2. Go to Part B.

---

## Part A2: Create the VM in VirtualBox

Use this part for VirtualBox on any host.

### Create a shared NAT Network first

This step lets the server and the victim talk to each other later.

1. Open VirtualBox.
2. Open **File** then **Tools** then **Network Manager**.
3. Select the **NAT Networks** tab.
4. Click **Create**.
5. Name the network `caldera-net`.
6. Leave the default subnet.
7. Confirm **Enable DHCP** is checked.
8. Click **Apply**.

### Build the VM

1. Click **New**.
2. Name the VM `caldera-server`.
3. Select the Ubuntu Server 22.04 ISO as the install medium.
4. Set memory to 4096 MB.
5. Set processors to 2.
6. Create a virtual disk of 30 GB.
7. Finish the wizard but do not start the VM yet.
8. Open **Settings** then **Network**.
9. Set **Adapter 1** to **Attached to: NAT Network**.
10. Set **Name** to `caldera-net`.
11. Click **OK**.
12. Start the VM.

The NAT Network gives the server internet for the install and lets the victim
reach it later. Plain NAT does not let VMs talk to each other, so do not use it.

Go to Part B.

---

## Part B: Install Ubuntu

These steps are the same in VMware and VirtualBox.

1. Boot the VM from the Ubuntu ISO.
2. Choose **Try or Install Ubuntu Server**.
3. Pick your language and keyboard.
4. Accept the default network settings.
5. Accept the default storage layout that uses the whole disk.
6. Create a user. Use a name you will remember, for example `student`.
7. Set a password you will remember.
8. On the software screen, check **Install OpenSSH server**.
9. Start the install and wait for it to finish.
10. Reboot when prompted.
11. Log in with the user and password you set.

---

## Part C: Install Caldera

Run these commands inside the Ubuntu VM. Copy one block at a time.

### Update the system

```bash
sudo apt update && sudo apt upgrade -y
```

### Install the base tools

```bash
sudo apt install -y git python3 python3-pip golang-go
```

### Install Node.js 18

The Caldera v5 web interface needs Node 18 or later. The Ubuntu default is too
old, so install a current version.

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```

### Check your versions

```bash
python3 --version
node --version
go version
```

You want Python 3.10 to 3.12. Do not use Python 3.14. Caldera does not build on
it yet. You want Node 18 or later. You want Go 1.17 or later.

### Clone Caldera at the latest release

Open the Releases page and note the newest version tag.

- https://github.com/apache/caldera/releases

Replace `x.x.x` below with that tag. Cloning a release tag avoids bugs found on
the development branch.

```bash
git clone https://github.com/apache/caldera.git --recursive --branch x.x.x
cd caldera
```

### Install the Python requirements

```bash
pip3 install -r requirements.txt
```

---

## Part D: First run and login

### Start the server and build the interface

The first run needs the `--build` flag. It bundles the web interface. This step
takes a few minutes.

```bash
python3 server.py --insecure --build
```

Leave this terminal open. The server runs in it.

### Find the server IP address

Open a second terminal into the VM and run this.

```bash
ip a
```

Write down the address on the `192.168` network. You need it for the victim
later. Call it the **server IP**.

### Log in

1. Open Chrome or Firefox on your host laptop.
2. Go to `http://<server IP>:8888`.
3. Log in with username `red` and password `admin`.

The `--insecure` flag sets those default credentials. Keep this lab private
because the credentials are public.

### Later restarts

After the first build you do not need the flag again unless you add a plugin.

```bash
python3 server.py --insecure
```

To stop the server, press `Ctrl+C` in its terminal.

---

## Part E: The connector between the victim and the host

This section explains how the Windows victim links to this server. You build the
victim in the next lab. Read this now so the design makes sense.

### The three pieces

- **The server.** This Ubuntu VM. It holds plugins and abilities. It shows the
  web interface on port 8888. It gives orders.
- **The agent.** A small program named Sandcat. It runs on the Windows victim.
  It is one file. It carries out orders.
- **The contact.** The network link the agent uses to reach the server.

### How the link forms

1. You open the server web interface.
2. You go to the **agents** page and copy a deploy command.
3. You run that command once on the Windows victim.
4. The command downloads the Sandcat agent from the server and starts it.
5. The agent beacons back to the server over HTTP on port 8888.
6. The agent appears in the agents list. The victim is now connected.

The word **beacon** means the agent checks in on a timer. It asks the server for
work, runs any command it receives, and returns the output. The server never
pushes into the victim. The agent always reaches out. This is why the victim can
sit behind NAT and still work.

### Why the network setup matters

The agent must reach the server IP on port 8888. Both VMs share one network from
Part A, so this works out of the box.

- On VMware, both VMs use NAT. They share a subnet and can talk.
- On VirtualBox, both VMs use the `caldera-net` NAT Network. They share a subnet
  and can talk.

When you build the victim, give it the same network setting as the server. Then
point its deploy command at `http://<server IP>:8888`.

### The server compiles the agent

You installed Go on the server for this reason. When you request a Windows agent,
the server compiles the Sandcat binary for Windows on demand. No manual build is
needed.

---

## Security reminders

- Keep both VMs on the private lab network.
- Do not forward port 8888 to the public internet.
- The default `red` and `admin` login is public knowledge. It is fine for a
  closed lab and nowhere else.
- Take a VM snapshot once the server runs. You can roll back if a lab breaks it.

---

## Next

The server is ready. The next lab builds the Windows victim, deploys the Sandcat
agent, and adds the Atomic plugin so your eleven tests load as Caldera abilities.
