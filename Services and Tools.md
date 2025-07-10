### Docker Compose
*Docker Compose is the backbone of most of my services.*

I use Docker Compose whenever I can—it's just so much easier to manage updates, dependencies, and restarts. If you haven't used it before, it's basically a way to define all your containers and their settings in a single YAML file, then bring them up or down with a single command. Highly recommend learning the basics!

---

### cron jobs
*Tasks that run automatically at specified times or intervals.*

Cron jobs are commonly used to automate repetitive tasks like backups, updates, or system maintenance, so you don't have to remember to run them manually.

**Backing up /home/ to external drive using rsync**
<br>*This gives me peace of mind that my files are safe, even if I forget to do it manually.*
I set up a simple cron job to back up my home directory every morning at 5AM. Here's the line from my crontab:
```
0 5 * * * rsync -aP /home/ /mnt/external_drive/horizon_backup/
```

### CrowdSec
*Crowd-sourced security.*

CrowdSec is a modern security tool that analyzes logs and detects suspicious activity, like brute-force attacks or port scans. What makes it unique is that it shares anonymized attack information with the community, so everyone benefits from up-to-date threat intelligence. I'm still experimenting with it, but so far it's been a set-and-forget layer of protection—alerts me if something weird is going on, and can automatically block bad actors.

### Duck DNS
*Dynamic DNS service, recommended when your ISP doesn't offer a static IP.*

Duck DNS keeps my server accessible from anywhere, even though my home IP changes from time to time. Super easy to set up, and free!

### Immich
*Self-hosted photo and video backup solution.*
- Used Docker Compose
- Accessible through browser and mobile app

Immich is my go-to for photo and video backups. I keep the heavy media files on an external HDD, but the database lives on the internal SSD for speed. All managed with Docker Compose, so updates are a breeze.

### Jellyfin
*Open-source media server for streaming movies and TV shows.*
- Used Docker Compose
- Accessible through browser

Jellyfin is my media server of choice. Streams movies and shows to any device on my network. I just point it at my media folders and let it do its thing. The web UI is super clean, and again, Docker Compose makes it trivial to manage.

### Minecraft Server
*It's Minecraft.*
- Used Docker Compose
- Accessible through Minecraft

I run a Minecraft server for friends and family. No need for fancy panels—just a Compose file and a couple of ports forwarded. Works great, and I can spin it up or down as needed.

### Pi-Hole
*Network-wide ad and tracker blocker.*
- Used Docker Compose
- Accessible through browser
- Set up on IP address: 192.168.0.200

Pi-Hole blocks ads and trackers for my whole network. I gave it a dedicated IP and set it as the main DNS in my router. The web interface is super handy for checking stats or whitelisting domains.
- Set up as primary DNS (**DHCP**) in router settings
- Router is using 1.1.1.1 and 1.0.0.1 as primary and secondary DNS

### Portainer
*Web UI for Docker management.*

Portainer is a lightweight web interface for managing Docker containers. I use it to quickly check which containers are running, view logs, restart services, and even update images—all from my browser. It's especially handy when I don't want to SSH in and type out Docker commands. Setup is as simple as running a Portainer container with Docker Compose.

### Rootkit Hunter (rkhunter)
*Security tool for checking for rootkits and suspicious files.*

Pretty self-explanatory. It's not perfect, but it's a good extra layer. Because I'm paranoid, I have rkhunter set up to run automatically every time I install or update packages with apt. This way, I get an extra check for rootkits whenever the system changes, without having to remember to run it manually.

### Samba
*File sharing between Linux, Windows, and Mac.*

Samba lets me share folders from the server to any device on my network. Super useful for moving files around or backing up from other computers.

### Webmin
*Web-based system administration.*

Webmin gives me a web UI for managing the server—user accounts, services, updates, and more. I don't use it every day, but it's nice to have for quick changes.

---

#### Other tools I use:
- **Neofetch**: Just for fun—shows system info in the terminal.
- **htop**: For checking resource usage. (I think this is included by default on most distros.)