## Docker Compose
*Docker Compose is the backbone of most of my services.*

I use Docker Compose whenever I can—it's just so much easier to manage updates, dependencies, restarts. If you haven't used it before, it's basically a way to define all your containers and their settings in a single YAML file, then bring them up or down with a single command. Highly recommend learning the basics!

Most of my services share a Docker network called `docker_network`, which lets containers talk to each other easily. You can create it with:
```
docker network create docker_network
```

---
## cron jobs
*Tasks that run automatically at specified times or intervals.*

Cron jobs are commonly used to automate repetitive tasks like backups, updates, or system maintenance, so you don't have to remember to run them manually.

**Daily git backup (5AM)**
<br>*Commits and pushes changes in my home directory to a private GitHub repo. Peace of mind that my configs are version-controlled.*
```
0 5 * * * /path/to/scripts/cron-git-backup.sh
```

**DuckDNS IP update (every 5 minutes)**
<br>*Keeps my dynamic DNS subdomain pointed at my current public IP.*
```
*/5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1
```

*For anything beyond simple scheduled tasks, I've mostly moved to **systemd timers** — see [[Configuration and Settings#Systemd-Timers]].*

---
## CrowdSec
*Crowd-sourced security — like a neighborhood watch for your server.*

CrowdSec is a modern security tool that analyzes logs and detects suspicious activity, like brute-force attacks or port scans. What makes it unique is that it shares anonymized attack information with the community, so everyone benefits from up-to-date threat intelligence.

I've gotten a lot more mileage out of it since the early days. Here's what it monitors now:
- **SSH login attempts** via the systemd journal
- **NPMplus (reverse proxy) access logs** — catches web-based attacks
- **iptables bouncer** — automatically blocks bad IPs at the firewall level
- **NPMplus Lua bouncer** — blocks bad actors directly at the reverse proxy before they even reach a service
- **Hub auto-updates** — a daily systemd timer keeps the threat intelligence collections up to date

It replaced fail2ban for me — same idea, but more modern and community-driven.

**Setup steps:**
1. Install CrowdSec repo: `curl -s https://packagecloud.io/install/repositories/crowdsec/crowdsec/script.deb.sh | sudo bash`
2. Install CrowdSec: `sudo apt install crowdsec`
3. Follow the prompts to set up the agent.
4. Install the firewall bouncer: `sudo apt install crowdsec-firewall-bouncer-iptables`
5. (Optional) Set up the NPMplus Lua bouncer — see the example config in the [repo](https://github.com/your-username/home-server).
6. Check decisions and alerts: `sudo cscli decisions list` and `sudo cscli alerts list`

---
## Duck DNS
*Dynamic DNS service, recommended when your ISP doesn't offer a static IP.*

Duck DNS keeps my server accessible from anywhere, even though my home IP changes from time to time. Super easy to set up, and free!

**Setup steps:**
1. Sign up at [duckdns.org](https://www.duckdns.org/) and create a subdomain.
2. On your server, install curl and cron if not already present on your system.
3. Make a directory, enter it, and create a new file duck.sh
```
mkdir duckdns
cd duckdns
nano duck.sh
```
4. Copy/paste this command into the file. You must change your **token** and **domain** to be the one you want to update.
```
echo url="https://www.duckdns.org/update?domains=yourdomain&token=your-token-here&ip=" | curl -k -o ~/duckdns/duck.log -K -
```
5. Exit the file. Press Ctrl+S then Ctrl+X.
6. Make the duck.sh file executable: `chmod 700 duck.sh`
7. Enter the file containing cron jobs: `crontab -e`
8. Paste this command at the bottom of crontab:
```
*/5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1
```
9. Exit the file. Press Ctrl+S then Ctrl+X.
10. Test the script: `./duck.sh`
11. Check if the attempt was successful: `cat duck.log` (OK if success, KO if not)

---
## Immich
*Self-hosted photo and video backup solution.*
- Used Docker Compose
- Accessible through browser and mobile app

Immich is my go-to for photo and video backups. I keep the heavy media files on an external HDD, but the database lives on the internal SSD for speed. All managed with Docker Compose, so updates are a breeze.

The setup now uses **Valkey** (a Redis fork) for caching, and the database has been upgraded to a newer Postgres image with vector search support.

**Setup steps:**
1. Visit the [Immich docs](https://docs.immich.app/install/docker-compose) for the latest docker-compose.yml file.
2. Copy the contents into a docker-compose.yml file on your system (I recommend making a dedicated directory).
3. Create a `.env` file with your database credentials and upload location.
4. Run `docker compose up -d` in the directory.
5. Access Immich via browser at `http://<server-ip>:2283` or mobile app and create your user account.

---
## Jellyfin
*Open-source media server for streaming movies and TV shows.*
- Used Docker Compose
- Accessible through browser

Jellyfin is my media server of choice. Streams movies and shows to any device on my network. I just point it at my media folders on the external drive and let it do its thing. The web UI is super clean, and again, Docker Compose makes it trivial to manage. Accessible externally via the reverse proxy.

**Setup steps:**
1. Visit the [Jellyfin website](https://jellyfin.org/docs/general/installation/container/#using-docker-compose) for a sample docker-compose.yml file.
2. Copy the contents into a docker-compose.yml file on your system (I recommend making a dedicated directory).
3. Map your media folders and set a config directory.
4. Run `docker compose up -d`.
5. Visit `http://<server-ip>:8096` to complete setup.

---
## Minecraft Server
*It's... Minecraft.*
- Used Docker Compose
- Accessible through Minecraft

I actually run two Minecraft servers — a **Java** edition and a **Bedrock** edition. Both use the excellent `itzg/minecraft-server` image with Fabric and a whole pile of Modrinth mods.

The Bedrock server uses **Geyser** and **Floodgate** to allow Bedrock (mobile/console) players to join the Java server. The Java server is the main one with the OG world.

**Setup steps:**
1. Visit [setupmc.com](https://setupmc.com/) to easily configure `docker-compose.yml` with your desired settings (world seed, mods, ports, player count, etc.).
2. Copy the contents into a docker-compose.yml file on your system (I recommend making a dedicated directory).
3. Run `docker compose up -d`.
4. Connect from Minecraft using your server's IP and port.

*Both compose files are available in the [repo](https://github.com/your-username/home-server) — `minecraft-docker-compose.yml` (Java) and `minecraft-bedrock-docker-compose.yml` (Bedrock).*

---
## NPMplus
*Reverse proxy and SSL termination — one entry point for all your services.*

NPMplus is a fork of Nginx Proxy Manager with some nice extras. It sits in front of all my web-facing services, handles SSL certificates (via Let's Encrypt), and routes traffic to the right container based on subdomain. So instead of remembering `http://10.0.0.20:8096`, I just go to `https://jellyfin.yourdomain.duckdns.org`.

It also integrates with CrowdSec via a Lua bouncer, which means bad actors get blocked before they even reach my services. Pretty neat.

**Setup steps:**
1. Use the compose file from the [repo](https://github.com/your-username/home-server) (`npmplus-docker-compose.yml`).
2. Run `docker compose up -d`.
3. Access the admin panel at `http://<server-ip>:81`.
4. Add proxy hosts for each service — set the subdomain, forwarding address/port, and enable SSL.
5. Make sure ports 80 and 443 are forwarded on your router.

*For more on how the reverse proxy fits into the network, see [[Networking and Remote Access#Reverse-Proxy-NPMplus]].*

---
## Paperless-ngx
*Scan it, OCR it, organize it, search it — document management done right.*

Paperless-ngx is a document management system that takes your scanned documents (receipts, bills, letters, whatever), runs OCR on them, and makes everything searchable and organized. It uses Postgres for the database, Gotenberg and Tika for document processing, and Redis as a message broker.

I back it up daily using a systemd timer that rsyncs the data volume and dumps the database.

**Setup steps:**
1. Use the compose file from the [repo](https://github.com/your-username/home-server) (`paperless-docker-compose.yml`).
2. Create a `docker-compose.env` file with your settings (admin user, secret key, etc.) — see the [Paperless-ngx docs](https://docs.paperless-ngx.com/configuration/).
3. Run `docker compose up -d`.
4. Access at `http://<server-ip>:8010`.

---
## n8n
*Workflow automation — self-hosted Zapier alternative.*

n8n lets you build automated workflows that connect different services together. Think "when X happens, do Y." I use it behind the reverse proxy, so it's accessible via a subdomain with SSL.

**Setup steps:**
1. Use the compose file from the [repo](https://github.com/your-username/home-server) (`n8n-docker-compose.yml`).
2. Set your subdomain and domain in the environment variables.
3. Run `docker compose up -d`.
4. Access via your reverse proxy URL.

---
## Plausible CE
*Privacy-friendly web analytics.*

Plausible is a lightweight, open-source analytics tool that doesn't use cookies and is fully GDPR compliant. The Community Edition runs self-hosted with Postgres and ClickHouse under the hood.

**Setup steps:**
1. Use the compose file from the [repo](https://github.com/your-username/home-server) (`plausible-docker-compose.yml`).
2. Generate a secret key: `openssl rand -base64 48`
3. Set `BASE_URL` and `SECRET_KEY_BASE` in the environment.
4. Run `docker compose up -d`.
5. Access at `http://<server-ip>:8001` or via your reverse proxy.

---
## Uptime Kuma
*Service monitoring dashboard — is everything still running?*

Uptime Kuma gives me a clean dashboard to monitor all my services. It pings each one on a schedule and alerts me if something goes down. LAN-only for now — I don't expose it externally.

**Setup steps:**
1. Use the compose file from the [repo](https://github.com/your-username/home-server) (`uptime-kuma-docker-compose.yml`).
2. Run `docker compose up -d`.
3. Access at `http://<server-ip>:3001` and add your monitors.

---
## Backrest
*Backup management with a web UI.*

Backrest provides a nice interface for managing backups. I have it set up to back up my home directory (read-only mount) to the external drive. A pre-backup script dumps all my databases to SQL files first, so those get captured too.

**Setup steps:**
1. Use the compose file from the [repo](https://github.com/your-username/home-server) (`backrest-docker-compose.yml`).
2. Adjust the source and destination volume mounts for your setup.
3. Run `docker compose up -d`.
4. Access at `http://<server-ip>:9898` and configure your backup plan.

---
## Changedetection
*Website change monitoring — get alerted when a page updates.*

Changedetection watches web pages for changes and notifies you when something is different. Uses a headless browser (Sockpuppetbrowser) to render JavaScript-heavy pages too.

**Setup steps:**
1. Use the compose file from the [repo](https://github.com/your-username/home-server) (`changedetection-docker-compose.yml`).
2. Run `docker compose up -d`.
3. Access at `http://<server-ip>:5000` and add URLs to watch.

---
## ConvertX
*File conversion with a clean web UI.*

ConvertX lets you convert files between formats right from your browser — documents, images, audio, video, you name it. Simple, fast, and runs locally so your files never leave your server.

**Setup steps:**
1. Use the compose file from the [repo](https://github.com/your-username/home-server) (`convertx-docker-compose.yml`).
2. Set `JWT_SECRET` to a secure random string.
3. Run `docker compose up -d`.
4. Access at `http://<server-ip>:3000`.

---
## Tandoor
*Recipe manager with meal planning.*

Tandoor is a self-hosted recipe manager — import recipes from the web, organize them, plan meals, and generate shopping lists. Still getting this one fully configured, but the compose is ready to go.

**Setup steps:**
1. Use the compose file from the [repo](https://github.com/your-username/home-server) (`tandoor-docker-compose.yml`).
2. Create a `.env` file with your database credentials — see the [Tandoor docs](https://docs.tandoor.dev/).
3. Run `docker compose up -d`.
4. Access at `http://<server-ip>:8050`.

---
## Hypermind
*Fun project — counts global instances of itself.*

Hypermind is a small service that connects to a network of other Hypermind instances and counts how many are running worldwide. Just a fun little thing to have running. Uses host networking.

**Setup steps:**
1. Use the compose file from the [repo](https://github.com/your-username/home-server) (`hypermind-docker-compose.yml`).
2. Run `docker compose up -d`.
3. Access at `http://<server-ip>:3002`.

---
## Syncthing
*File sync across devices — like Dropbox, but yours.*

Syncthing keeps folders in sync across multiple devices without needing a cloud service. I have it running on `horizon` as an always-on relay, syncing with my desktop and laptop. It just works — files show up on all devices within seconds.

**Setup steps:**
1. Install: `sudo apt install syncthing`
2. Enable and start: `sudo systemctl enable --now syncthing@your-username`
3. Access the web UI at `http://<server-ip>:8384`.
4. Install Syncthing on your other devices and add them as remote devices.
5. Set up shared folders from the web UI.

---
## Tailscale
*Mesh VPN — access your server from anywhere, no port forwarding needed.*

Tailscale creates a secure, encrypted network between all your devices, no matter where they are. It's incredibly easy to set up and "just works." I use it to access my server, Home Assistant, and other services from anywhere.

**Setup steps:**
1. Install: `curl -fsSL https://tailscale.com/install.sh | sh`
2. Authenticate: `sudo tailscale up`
3. Log in via the URL it gives you.
4. Install Tailscale on your other devices and sign in with the same account.

*For more details on how Tailscale fits into my network, see [[Networking and Remote Access#Tailscale]].*

---
## Pi-Hole *(retired)*
*Network-wide ad and tracker blocker.*

> **Note:** I've since switched to **AdGuard Home** running on my Home Assistant box (see [[Smart Home]]). Pi-Hole served me well, but AdGuard's integration with Home Assistant made the switch a no-brainer — it was stupid easy to set up as an add-on and I didn't see a reason to keep running a separate container for it.

Pi-Hole blocks ads and trackers for your whole network by acting as a DNS sinkhole. Set it as your network's DNS server and it filters out known ad/tracker domains.

**Setup steps (for reference):**
1. Visit the [Pi-Hole repo](https://github.com/pi-hole/docker-pi-hole) for a sample docker-compose.yml file.
2. Copy the contents into a docker-compose.yml file on your system (I recommend making a dedicated directory).
3. Set the container to use a static IP (e.g., 192.168.0.200). Ensure this IP is not already in use by logging into your router. Or just pray.
4. Map ports 53 (DNS) and 80 (web UI).
5. Run `docker compose up -d`.
6. Set your router's DNS to point to the Pi-Hole IP.
7. Access Pi-Hole at `<the-static-ip-you-just-set>/admin` for further configuration.

---
## Portainer
*Web UI for Docker management.*

Portainer is a lightweight web interface for managing Docker containers. I use it to quickly check which containers are running, view logs, restart services, and even update images—all from my browser. It's especially handy when I don't want to SSH in and type out Docker commands. Setup is as simple as running a Portainer container with Docker Compose.

**Setup steps:**
1. Visit the [Earthly.dev guide](https://earthly.dev/blog/portainer-for-docker-management/) for a sample docker-compose.yml file.
2. Copy the contents into a docker-compose.yml file on your system (I recommend making a dedicated directory).
3. Map port 9443 (or 9000 for HTTP).
4. Run `docker compose up -d`.
5. Access Portainer at `https://<server-ip>:9443` and create your admin user.

---
## Rootkit Hunter (rkhunter)
*Security tool for checking for rootkits and suspicious files.*

Pretty self-explanatory. It's not perfect, but it's a good extra layer. Because I'm paranoid, I have rkhunter set up to run automatically every time I install or update packages with apt. This way, I get an extra check for rootkits whenever the system changes, without having to remember to run it manually.

**Setup steps:**
1. Install: `sudo apt install rkhunter`
2. Run a scan: `sudo rkhunter --check`
3. (Optional) Set up a cron job or hook to run after apt updates.

---
## Samba
*File sharing between Linux, Windows, and Mac.*

Samba lets me share folders from the server to any device on my network. Super useful for moving files around or backing up from other computers.

**Setup steps:**
1. Install: `sudo apt install samba`
2. Edit `/etc/samba/smb.conf` to add your shared folders.
3. Create Samba users: `sudo smbpasswd -a <username>`
4. Restart Samba: `sudo systemctl restart smbd`
5. Access shares from other devices using the server's IP.

---
## Webmin
*Web-based system administration.*

Webmin gives me a web UI for managing the server—user accounts, services, updates, and more. I don't use it every day, but it's nice to have for quick changes. Currently running v2.610 on port 10000, restricted to Tailscale access only.

**Setup steps:**
1. Download and install the Webmin .deb package from [webmin.com](https://www.webmin.com/download.html).
2. Install with `sudo dpkg -i webmin_*.deb` (resolve dependencies with `sudo apt --fix-broken install` if needed).
3. Access Webmin at `https://<server-ip>:10000` in your browser.

---

#### Other tools I use:
- **neofetch**: Just for fun. Shows system info in the terminal with cool ASCII art.
- **lolcat**: Make your terminal output RGB because more colors = better.
- **figlet**: Generates large ASCII art text banners in your terminal.
- **btop**: A modern, colorful resource monitor that looks waaay cooler than htop.
