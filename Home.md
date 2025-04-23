## Setup
#### Hardware
**2020 Intel MacBook Pro, 13-inch**
- Intel Core i5-8257U CPU @ 1.40GHz
- Iris Plus Graphics 645
- 16GB RAM
- Two Thunderbolt 3 ports
*Reasoning: Broke the screen and it was just lying around, realized a whole new computer isn't necessary for a server!*

**Tenda SG105 Switch**
- 5x 10/100/1000Mbps RJ45 (aka Ethernet) ports
- Unmanaged
*Reasoning: While this isn't absolutely necessary, since I set up the server next to my PC and wanted to connected both to ethernet, this reduces the amount of wires across the house. Also, this was the cheapest option.*

**A bunch of RJ45 cables (rated for at least 1Gbps)**
- Router <--> Switch
- Switch <--> Server
- Switch <--> PC
- Switch <--> Raspberry Pi (tbd!)



1. Gather hardware components or determine if MacBook can work
	- The laptop is sufficient.
2. Choose server distro
	- Chose Ubuntu Server.
3. Set up server OS
	- Reset/restored laptop.
	- Flashed USB with the .iso file using balenaEtcher.
4. Set necessary [[Configuration and Settings|configs and settings|]]
5. Learn about [[Docker]] and Compose
6. Set up [[services and other tools|Services-and-Tools]]
	- Pi-Hole
	- Media streaming
	- Game (Minecraft) server
	- Monitoring panel
	- Photo backup/access
	- File hosting
	- File transfer
	- Dynamic DNS
7. Determine if I can host a website
	- Just going to use GitHub Pages for now.
8. Harden security
	- Followed suggestions from [imthenachoman/How-To-Secure-A-Linux-Server](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server) and Lynis audit performed on the system itself.
9. Open Jellyfin, Immich, Minecraft, and other services to internet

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