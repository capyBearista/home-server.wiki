# Overview
### Hardware
**2020 Intel MacBook Pro, 13-inch**
- Intel Core i5-8257U CPU @ 1.40GHz
- Iris Plus Graphics 645
- 16GB RAM
- 512GB SSD
- 2x Thunderbolt 3 ports
- + a USB-C hub - with USB-A, USB-C, HDMI ports
- + a USB-C to Ethernet adapter
<br>*Reasoning: My previous laptop, with a broken screen and a degraded battery life. It was just lying around until I realized a whole new computer isn't necessary to host a server!*

**Tenda SG105 Switch**
- 5x 10/100/1000Mbps RJ45 (aka Ethernet) ports
- Unmanaged
<br>*Reasoning: This isn't absolutely necessary, but since I set up the server next to my PC and wanted to connected both to ethernet, this reduces the amount of wires going across the house. This switch in particular was the cheapest option.*

**A bunch of RJ45 cables (rated for at least 1Gbps)**
- Router <--> Switch
- Switch <--> Server
- Switch <--> PC
- Switch <--> Raspberry Pi (TBD!)

**USB Flash Drive**
- Anything at least 4GB in size will do

**2TB Seagate Portable HDD**
- Model: STDR2000102
<br>*Reasoning: The 512GB storage on the MacBook felt too tight, so I decided to use this external disk I had on hand that I was already using to backup my photos.*
### Software
**Ubuntu Server**
- Ubuntu 24.04.2 LTS (codename: noble)
- System requirements can be found [here](https://documentation.ubuntu.com/server/reference/installation/system-requirements/#system-requirements)
<br>*Reasoning: Ubuntu was pretty much the only distro/name I knew about when I started this project, and the Server version seemed reputable. The LTS version in particular is guaranteed five years of security and maintenance updates. It's pretty easy to set up. **Desktop versions of Linux work too;** they just take up a little more space.*

**balenaEtcher**
- Disk imaging utility to put the OS .iso onto a drive
- Free and open-source
<br>*Reasoning: Makes the process of flashing the Ubuntu Server image onto the USB drive incredibly simple and easy. ⚠️ This program has **ads**. Additionally, as of 2024, balenaEtcher seems to be sending the file name of the image and USB drive models to the Balena company and who knows where else. I recommend **[Rufus](https://rufus.ie/)** from now on. More info here: https://tails.net/news/rufus/index.en.html*

# Setup Process
1. Download the OS of your choice's .iso file.
	- We will be using Ubuntu Server here.
2. Flash the USB using the imaging utility.
	- This will **WIPE** the USB completely.
3. **BACK UP** the computer before proceeding further.
	- We will be starting fresh when installing Ubuntu (as it will be the only OS running 24/7 anyway).
4. Plug the USB into the to-be server computer (I'm calling it PC from now on), and ensure the PC is completely shut down.
5. Turn on the PC while holding the appropriate key (*Option/Alt* on Mac, check your PC's specs online for the right key).
	- This will get you to the boot menu or similar screen where you can navigate to one.
6. Select the USB drive you just flashed.
	- This will trigger the installation steps for Ubuntu Server (or whatever you downloaded)!
7. ...
 
<br>
<br>


8. Set necessary [[Configuration and Settings|configs and settings|]]
9. Learn about [[Docker]] and Compose
<<<<<<< HEAD
<<<<<<< HEAD
10. Set up [[Services and Tools|services and other tools]]
=======
10. Set up [[services and other tools|Services-and-Tools]]
=======
10. Set up [[services and other tools|Services-and-Tools]]
=======
10. Set up [[Services-and-Tools|services-and-other-tools]]
>>>>>>> origin/master
>>>>>>> origin/master
	- Pi-Hole
	- Media streaming
	- Game (Minecraft) server
	- Monitoring panel
	- Photo backup/access
	- File hosting
	- File transfer
	- Dynamic DNS
11. Determine if I can host a website
	- Just going to use GitHub Pages for now.
12. Harden security
	- Followed suggestions from [imthenachoman/How-To-Secure-A-Linux-Server](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server) and Lynis audit performed on the system itself.
13. Open Jellyfin, Immich, Minecraft, and other services to internet

## Stats
Server IP address: 192.168.0.100
Dynamic DNS: Duck DNS (format is NAME.duckdns.org:port)
Accessible Services
- Immich: port 2283
- Jellyfin: port 8096
- Minecraft: port 25565
- Webmin: port 10000
- Portainer: port 9443
- Pi-Hole: 192.168.0.200
