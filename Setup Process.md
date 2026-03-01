## Hardware
*You don't need top-of-the-line hardware*...

> **Note:** This page covers the original setup of `horizon`, my primary server (a repurposed MacBook Pro). The ZimaBoard running Home Assistant and the UGREEN NAS came later — you can read about those on the [[Smart Home]] and [[Services and Tools]] pages.

**2020 Intel MacBook Pro, 13-inch**
- Intel Core i5-8257U CPU @ 1.40GHz
- Iris Plus Graphics 645
- 16GB RAM
- 512GB SSD
- 2x Thunderbolt 3 ports
	- a USB-C hub - with USB-A, USB-C, HDMI ports
	- a USB-C to Ethernet adapter
<br>*Reasoning: My previous laptop, with a broken screen and a degraded battery life. Luckily, you don't need either to run a perfectly functional server!

**Tenda SG105 Switch**
- 5x 10/100/1000Mbps RJ45 (aka Ethernet) ports
- Unmanaged
<br>*Reasoning: This isn't absolutely necessary, but since I set up the server next to my PC and wanted to connected both to ethernet, this reduces the amount of wires going across the house. This switch in particular was the cheapest option.*

**A bunch of RJ45 cables (rated for at least 1Gbps)**
- Router <--> Switch
- Switch <--> Server
- Switch <--> PC
- Switch <--> Raspberry Pi (TBD!)

**2TB Seagate Portable HDD**
- Model: STDR2000102
<br>*Reasoning: The 512GB storage on the MacBook felt too tight, so I decided to use this external disk I had on hand that I was already using to backup my photos.*

**USB Flash Drive** (required during setup)
- Anything at least 4GB in size should work
## Software
[**Ubuntu Server**](https://ubuntu.com/download/server)
- Ubuntu 24.04 LTS — codename: noble
- System requirements can be found [here](https://documentation.ubuntu.com/server/reference/installation/system-requirements/#system-requirements)
<br>*Reasoning: Ubuntu was pretty much the only distro/name I knew about when I started this project, and the Server version seemed reputable. The LTS version in particular is guaranteed five years of security and maintenance updates for free. It's pretty easy to set up. **Desktop versions of Linux work too;** they just take up a little more space.*

[**Rufus**](https://rufus.ie/en/) (required during setup)
- Disk imaging utility to put the OS .iso onto a drive
- Free and open-source
<br>*Reasoning: Makes the process of flashing an image onto a USB drive incredibly simple and easy.*

## Steps
1. Download the OS of your choice's .iso file.
	- We will be using Ubuntu Server.  [[ubuntu_download.png]]
2. Flash your USB using the imaging utility.
	- This will **WIPE** the USB completely. This is what Rufus should look like, if you're using it:  [[rufus_flashing.png]]
3. **BACK UP** any important files.
	- We will be starting fresh when installing Ubuntu (as it will be the only OS running 24/7 anyway). All current files will be wiped.
4. Plug the USB into the to-be server computer and shut it down. 
5. Turn on the computer while holding the appropriate key (*Option* or *Alt* on Mac, check your PC's specs online for the right key).
	- This will get you to the boot menu or similar screen where you can navigate to one. MacOS's boot menu looks like this:  [[macos_bootmenu.png]]
6. Select the USB drive you just flashed.
	- This will trigger the installation for Ubuntu Server (or whatever OS you downloaded)! *For a brief and helpful guide to the installation process, check out this video:* https://www.youtube.com/watch?v=K2m52F0S2w8
	- You'll get a bunch of messages, similar to those shown here, before you're brought to the installation menu: [[ubuntu_initial_install.png]]
7. You can essentially select the default options from this point. Very little input from us is required for our case. However...
	- be sure to de-select the "Set up this disk as an LVM group" when you see it; we won't need it.
	- after you enter a name for the server and a username and password, make sure the "Install OpenSSH server" box is checked on the next screen. This will allow us to connect to our server remotely (and not need to interface with it physically).
	- you can skip installing additional services during this process, unless you have a specific one in mind already.
8. The installation process will proceed, and you should in the OS for real after a few minutes!
9. Run `sudo apt update` and `sudo apt upgrade` to bring all the packages on your all-new system up to date.
	- `sudo apt update` refreshes the system's list of available software packages from their repositories
	- `sudo apt upgrade` upgrades installed packages to the latest versions that are available from said repositories

> [!Note]
> Here's where things will start to diverge a bunch if you're planning on doing different things with your server. *Feel free to experiment!*

10. Set up the necessary [[configs and settings|Configuration-and-Settings]].
11. Learn about containerization and tools such as Docker and Docker Compose.
12. Set up [[services and other tools|Services-and-Tools]].
13. Harden your security
	- I followed a few suggestions from [imthenachoman/How-To-Secure-A-Linux-Server](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server) and ran a Lynis audit on my system, but a lot of these are a bit overkill.
14. (Optional) Open your services to internet, so you can access them from anywhere!