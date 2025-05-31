### Hardware
*You don't need top-of-the-line hardware*...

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

**2TB Seagate Portable HDD**
- Model: STDR2000102
<br>*Reasoning: The 512GB storage on the MacBook felt too tight, so I decided to use this external disk I had on hand that I was already using to backup my photos.*

**USB Flash Drive** (required for setup)
- Anything at least 4GB in size should work
### Software
[**Ubuntu Server**](https://ubuntu.com/download/server)
- Ubuntu 24.04.2 LTS — codename: noble
- System requirements can be found [here](https://documentation.ubuntu.com/server/reference/installation/system-requirements/#system-requirements)
<br>*Reasoning: Ubuntu was pretty much the only distro/name I knew about when I started this project, and the Server version seemed reputable. The LTS version in particular is guaranteed five years of security and maintenance updates for free. It's pretty easy to set up. **Desktop versions of Linux work too;** they just take up a little more space.*

[**Rufus**](https://rufus.ie/en/) (required for setup)
- Disk imaging utility to put the OS .iso onto a drive
- Free and open-source
<br>*Reasoning: Makes the process of flashing an image onto a USB drive incredibly simple and easy.*

**Docker**

**Pi-Hole**

**Jellyfin**

**Immich**

**Portainer**

**Minecraft Server**

