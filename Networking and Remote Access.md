This page covers all the networking bits that keep the homelab accessible — from the local network setup to how I reach my services from anywhere in the world.

## Network Topology

The homelab lives on a flat network at SITE-S (the house). No VLANs — just a simple setup that works.

**Router:** TP-Link Deco BE11000 (3-node mesh)
- Main node upstairs (connected to modem)
- Satellite nodes on the main floor and basement
- Subnet: `10.0.0.0/22`
- Gateway: `10.0.0.1`

**Key devices on the network:**

| Device | LAN IP | Role |
|:---|:---|:---|
| `horizon` | 10.0.0.20 | Primary server (Ubuntu) |
| `homeassistant` | 10.0.0.10 | Smart home hub (HAOS) |
| `ZeroDawn` | 10.0.0.30 | NAS |

All three are on wired Ethernet for reliability. Everything else (cameras, smart plugs, phones, laptops) connects over Wi-Fi via the mesh.

---

## Tailscale
*Access your stuff from anywhere without opening ports.*

Tailscale is a mesh VPN built on WireGuard. It creates a secure, encrypted network between all your devices — no matter where they are. Each device gets a stable `100.x.x.x` IP that works from anywhere.

I use Tailscale to:
- SSH into `horizon` from my laptop when I'm away from home
- Access Webmin and other LAN-only services remotely
- Connect to Home Assistant from anywhere
- Keep all my devices on one virtual network

All my devices are on the same Tailnet:

| Device | Tailscale IP | OS |
|:---|:---|:---|
| `horizon` | 100.x.x.x | Linux |
| `homeassistant` | 100.x.x.x | Linux (HAOS) |
| `chroma` | 100.x.x.x | Windows |
| `prophet` | 100.x.x.x | Windows |
| `car-spi` | 100.x.x.x | Linux |

**Setup:** Install Tailscale on each device, sign in with the same account, and they can all see each other. That's literally it. It's almost *too* easy.

```
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

On Home Assistant, Tailscale runs as an add-on — same idea, just a couple of clicks in the add-on store.

---

## DuckDNS & Dynamic DNS
*So you can reach your server even when your ISP changes your IP.*

Most home internet connections get a *dynamic* public IP — it changes occasionally, which means if you're trying to reach your server from outside your network, the address you had yesterday might not work tomorrow.

DuckDNS is a free dynamic DNS service that gives you a subdomain (like `yourdomain.duckdns.org`) and keeps it pointed at your current public IP. A tiny script runs every 5 minutes on the server to update it.

This is what makes the reverse proxy URLs (like `https://jellyfin.yourdomain.duckdns.org`) work from anywhere — the DNS always resolves to the right IP.

*Full setup steps are on the [[Services and Tools#Duck-DNS]] page.*

---

## Reverse Proxy (NPMplus)
*One entry point, one port, all your services.*

Without a reverse proxy, accessing services means remembering a bunch of IPs and ports:
- `http://10.0.0.20:8096` for Jellyfin
- `http://10.0.0.20:2283` for Immich
- `http://10.0.0.20:8010` for Paperless
- ...you get the idea

NPMplus (a fork of Nginx Proxy Manager) sits in front of everything on ports 80 and 443. It routes traffic based on subdomain and handles SSL certificates automatically via Let's Encrypt:

| Subdomain | Service | Backend Port |
|:---|:---|:---|
| `jellyfin.yourdomain.duckdns.org` | Jellyfin | 8096 |
| `immich.yourdomain.duckdns.org` | Immich | 2283 |
| `paperless.yourdomain.duckdns.org` | Paperless-ngx | 8000 |
| `n8n.yourdomain.duckdns.org` | n8n | 5678 |
| `plausible.yourdomain.duckdns.org` | Plausible CE | 8000 |
| `convertx.yourdomain.duckdns.org` | ConvertX | 3000 |

It also integrates with CrowdSec via a Lua bouncer, so malicious traffic gets blocked before it even reaches a service.

*Full setup and compose file details on the [[Services and Tools#NPMplus]] page.*

---

## Port Forwarding
*The old-school way to make services reachable from the internet.*

For the reverse proxy to work, and for some services that need direct access (like Minecraft), certain ports need to be forwarded on the router:

| Port | Protocol | Service | Notes |
|:---|:---|:---|:---|
| 80 | TCP | NPMplus | HTTP → redirects to HTTPS |
| 443 | TCP & UDP | NPMplus | HTTPS (all reverse-proxied services) |
| 22 | TCP | SSH | Forwarded as external port 2222 |
| 25565 | TCP | Minecraft Java | Main Java server |
| 25566 | TCP | Minecraft Bedrock | Bedrock via Geyser |
| 19132 | UDP | Minecraft Bedrock | Bedrock native protocol |

Everything else (Portainer, Uptime Kuma, Syncthing, Webmin, etc.) is *not* port-forwarded — accessible only on the LAN or via Tailscale. No need to expose management tools to the internet.

---

## DNS
*Network-wide ad blocking and custom DNS.*

**AdGuard Home** runs on the `homeassistant` ZimaBoard as a Home Assistant add-on. It serves as the network's DNS server, blocking ads and trackers for every device on the network — no client-side setup needed.

This replaced Pi-Hole, which I used to run as a Docker container on `horizon`. AdGuard Home was stupid easy to set up as a Home Assistant add-on, and having DNS on a separate box from the main server felt cleaner. One fewer container to manage on `horizon`.

The router's DHCP is configured to hand out the `homeassistant` IP as the DNS server for all devices on the network.

*For more on the Pi-Hole → AdGuard switch, see [[Services and Tools#Pi-Hole]].*
