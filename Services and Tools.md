### Docker Compose
*Docker Compose is the backbone of most of my services.*

I use Docker Compose for almost everything—it's just so much easier to manage updates, dependencies, and restarts. If you haven't used it before, it's basically a way to define all your containers and their settings in a single YAML file, then bring them up or down with a single command. Highly recommend learning the basics!

### cron jobs
- **Backing up /home/ to external drive using rsync**

I set up a simple cron job to back up my home directory every morning at 5AM. Here's the line from my crontab:
```
0 5 * * * rsync -aP /home/ /mnt/external_drive/horizon_backup/
```
*This gives me peace of mind that my files are safe, even if I forget to do it manually.*
	
### Duck DNS
- *Dynamic DNS service, recommended when your ISP doesn't offer a static IP.*

Duck DNS keeps my server accessible from anywhere, even though my home IP changes from time to time. Super easy to set up, and free!

### Immich
- Used Docker Compose
- Media is stored on external drive, database stored on internal drive

Immich is my go-to for photo and video backups. I keep the heavy media files on an external HDD, but the database lives on the internal SSD for speed. All managed with Docker Compose, so updates are a breeze.

### Jellyfin
- Used Docker Compose
- Accessible through browser

Jellyfin is my media server of choice. Streams movies and shows to any device on my network. I just point it at my media folders and let it do its thing. The web UI is super clean, and again, Docker Compose makes it trivial to manage.

### Minecraft Server
- AMP Game Panel unnecessary
- Used Docker Compose
- Accessible through Minecraft

I run a Minecraft server for friends and family. No need for fancy panels—just a Compose file and a couple of ports forwarded. Works great, and I can spin it up or down as needed.

### Pi-Hole
- Used Docker Compose
- Accessible through browser
- Set up on IP address: 192.168.0.200
- Set up as primary DNS (**DHCP**) in router settings
    - Router is using 1.1.1.1 and 1.0.0.1 as primary and secondary DNS

Pi-Hole blocks ads and trackers for my whole network. I gave it a dedicated IP and set it as the main DNS in my router. The web interface is super handy for checking stats or whitelisting domains.

### Rootkit Hunter (rkhunter)
*Security tool for checking for rootkits and suspicious files.*

I run rkhunter every so often to make sure nothing sketchy has made its way onto the server. It's not perfect, but it's a good extra layer.

### Samba
*File sharing between Linux, Windows, and Mac.*

Samba lets me share folders from the server to any device on my network. Super useful for moving files around or backing up from other computers.

### Webmin
*Web-based system administration.*

Webmin gives me a web UI for managing the server—user accounts, services, updates, and more. I don't use it every day, but it's nice to have for quick changes.

---

#### Other tools I use (but not as services):
- **Portainer**: For managing Docker containers with a web UI. Makes it easy to see what's running and restart things if needed.
- **CrowdSec**: Crowd-sourced security tool. Still experimenting with this one.
- **Neofetch**: Just for fun—shows system info in the terminal.
- **htop**: For checking resource usage. (I think this is included by default on most distros.)
