### Hardware
*You don't need top-of-the-line hardware*...

What started as a single laptop has grown a little over time. Here's everything that makes up the homelab today:

#### The Original Server

**2020 Intel MacBook Pro, 13-inch** — `horizon`
- Intel Core i5-8257U CPU @ 1.40GHz
- Iris Plus Graphics 645
- 16GB RAM
- 512GB SSD
- 2x Thunderbolt 3 ports
	- a USB-C hub - with USB-A, USB-C, HDMI ports
	- a USB-C to Ethernet adapter
<br>*Reasoning: My previous laptop, with a broken screen and a degraded battery life. Luckily, you don't need either to run a perfectly functional server!*

**2TB Seagate Portable HDD**
- Model: STDR2000102
<br>*Reasoning: The 512GB storage on the MacBook felt too tight, so I decided to use this external disk I had on hand that I was already using to backup my photos.*

#### Network Gear

**TP-Link Deco BE11000 (3-node mesh)**
- Tri-band Wi-Fi 7 mesh system
- 3 nodes covering the whole house
<br>*Reasoning: Moving to a bigger house meant the old single router wasn't cutting it. The Deco mesh gives solid coverage across all three floors and the yard.*

**Tenda SG105 Switch**
- 5x 10/100/1000Mbps RJ45 (aka Ethernet) ports
- Unmanaged
<br>*Reasoning: This isn't absolutely necessary, but since I set up the server next to my PC and wanted to connected both to ethernet, this reduces the amount of wires going across the house. This switch in particular was the cheapest option.*

**Netgear Nighthawk AX5200 (RAX48)**
- Previous main router — role TBD
<br>*Reasoning: Kept around as a potential "dumb" switch, or might become a dedicated wireless network for VR wireless gaming.*

**A bunch of RJ45 cables (rated for at least 1Gbps)**
- Router <--> Switch
- Switch <--> Server
- Switch <--> PC

#### Newer Additions

**UGREEN NASync DXP2800** — `ZeroDawn`
- Intel N100 CPU
- 8GB DDR5 RAM
- 2x SATA drive bays, 2x M.2 SSD slots
- 1x 2.5GbE Ethernet
- 32GB eMMC
- OS: UGOS
<br>*Reasoning: I wanted proper network storage and a dedicated place for Jellyfin eventually. The DXP2800 is compact, affordable, and packs a surprisingly capable CPU for a NAS.*

**ZimaBoard 232** — `homeassistant`
- Intel Celeron N3350 @ 1.10GHz
- ~1.8 GB RAM
- 32GB eMMC (HAOS boot partitions)
- Kingston SA400S37 240GB SSD (data drive)
- Runs Home Assistant OS
<br>*Reasoning: Got this from an internship. It's small, quiet, low-power, and perfect as a dedicated smart home hub. Started with CasaOS but switched to Home Assistant OS for better add-on and integration support.*

**Zooz 800 Z-Wave Stick**
- USB Z-Wave controller for Home Assistant
<br>*Reasoning: Z-Wave is great for home automation — it doesn't use Wi-Fi (so no network congestion), has great range, and the devices are super reliable.*

**Raspberry Pi 4B** — `car-spi`
- Future ML project (car model identification)
- Currently sitting idle at the house
<br>*Reasoning: A fun project for later — building a small ML model to identify car makes and models. The Pi is perfect for lightweight inference at the edge.*

#### Other

**USB Flash Drive** (required during setup)
- Anything at least 4GB in size should work

### Software
[**Ubuntu Server**](https://ubuntu.com/download/server)
- Ubuntu 24.04 LTS — codename: noble
- System requirements can be found [here](https://documentation.ubuntu.com/server/reference/installation/system-requirements/#system-requirements)
<br>*Reasoning: Ubuntu was pretty much the only distro/name I knew about when I started this project, and the Server version seemed reputable. The LTS version in particular is guaranteed five years of security and maintenance updates for free. It's pretty easy to set up. **Desktop versions of Linux work too;** they just take up a little more space.*

[**Rufus**](https://rufus.ie/en/) (required during setup)
- Disk imaging utility to put the OS .iso onto a drive
- Free and open-source
<br>*Reasoning: Makes the process of flashing an image onto a USB drive incredibly simple and easy.*

**Docker (and Compose)**
- The backbone of most services — see [[Services and Tools]]

**Tailscale**
- Mesh VPN that connects all my devices across sites — see [[Networking and Remote Access]]

**CrowdSec**
- Crowd-sourced IDS/IPS for monitoring and blocking threats — see [[Services and Tools]]

**Home Assistant OS**
- Runs on the ZimaBoard as a dedicated smart home hub — see [[Smart Home]]
