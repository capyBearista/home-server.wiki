## Setup
**Not necessarily in order**
1. Gather hardware components or determine if MacBook can work
	- The laptop is sufficient.
2. Choose server distro
	- Chose Ubuntu Server.
3. Set up server OS
	- Reset/restored laptop.
	- Flashed USB with the .iso file using balenaEtcher.
4. Set necessary [[Configurations and Settings|configs and settings]]
5. Learn about [[Docker]] and Compose
6. Set up [[Services and Tools|services and other tools]]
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
IP address: 192.168.0.100
Dynamic DNS: Duck DNS - <NAME>.duckdns.org
Accessible Services 
- Immich: port 2283
- Jellyfin: port 8096
- Minecraft: port 25565
- Pi-Hole: (http://)192.168.0.200/admin
- Webmin: (https://)192.168.0.100:10000