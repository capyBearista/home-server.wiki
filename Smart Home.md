The smart home side of the homelab is a relatively recent addition, but it's been a lot of fun to set up. Everything runs through Home Assistant on a dedicated little single-board computer.

## Home Assistant
*The brain of the smart home.*

Home Assistant is an open-source home automation platform that lets you control and automate all your smart devices from one place. It supports a *ridiculous* number of integrations — Z-Wave, Zigbee, Wi-Fi devices, cameras, you name it.

I'm running Home Assistant OS (HAOS), a full operating system that includes Home Assistant, a supervisor for managing add-ons, and everything you need out of the box. Way easier than running it in a Docker container (which is how I started). The switch to HAOS gave me access to the full add-on ecosystem, which is where a lot of the magic happens.

Access it via the web UI at `http://<homeassistant-ip>:8123`, or use the Home Assistant mobile app.

---

## The ZimaBoard
*Small, quiet, and perfect for the job.*

The ZimaBoard 232 is a tiny single-board computer — think Raspberry Pi, but with an x86 processor and a SATA port. I got it from an internship, and it sat around until I decided to put it to work as a dedicated smart home hub.

**Specs:**
- Intel Celeron N3350 @ 1.10GHz
- ~1.8 GB RAM
- 32GB eMMC (boot drive for HAOS)
- Kingston 240GB SSD via SATA (data, add-ons, config, backups)
- Connected via Ethernet to the router's main node

It started life running CasaOS, which has a nice UI for deploying containers. But as I dug deeper into Home Assistant, I realized the containerized version was limiting — no add-on support, no supervisor, harder to manage. Flashing HAOS onto it was the right call. Now it runs quietly in a corner, doing its thing 24/7.

---

## Z-Wave
*Reliable home automation without clogging your Wi-Fi.*

Z-Wave is a wireless protocol designed specifically for smart home devices. Unlike Wi-Fi-based devices, Z-Wave:
- Uses its own radio frequency (908 MHz in the US), so it doesn't compete with your Wi-Fi
- Creates a mesh network — devices relay signals to each other, extending range
- Is low-power and very reliable

I use a **Zooz 800 Z-Wave Stick** plugged into the ZimaBoard, managed by the **Z-Wave JS** add-on in Home Assistant. Currently controlling 3 smart plugs, with plans to add more devices.

The Zooz 800 stick was a great choice. It's got surprisingly good range, and the Zooz community is really active with firmware updates.

---

## Eufy Security
*Cameras, locks, and doorbells — all local.*

I have a handful of Eufy security devices around the house, all integrated with Home Assistant via the **eufy-security-ws** add-on.

| Device | Model | Qty | What it does |
|:---|:---|:---:|:---|
| Outdoor Camera | SoloCam E30 | 4 | Motion-triggered recording around the house |
| Smart Lock | Smart Lock C220 | 1 | Front door — lock/unlock from HA or phone |
| Video Doorbell | Doorbell E340 | 1 | See who's at the door from anywhere |
| Indoor Camera | Indoor Cam E30 | 1 | Indoor monitoring |

The `eufy-security-ws` add-on provides a WebSocket bridge between Eufy's proprietary system and Home Assistant. It's not official, but it works well and keeps everything local — no need to route video through Eufy's cloud if you don't want to.

---

## Add-ons
*The stuff that makes HAOS so powerful.*

One of the biggest reasons I switched to HAOS was the add-on ecosystem. Here's what's running:

| Add-on | What it does |
|:---|:---|
| **Tailscale** | Mesh VPN — access HA from anywhere (see [[Networking and Remote Access#Tailscale]]) |
| **Duck DNS** | Dynamic DNS updates for the public IP |
| **Z-Wave JS** | Manages the Zooz 800 Z-Wave stick and all Z-Wave devices |
| **AdGuard Home** | Network-wide DNS ad/tracker blocking (replaced Pi-Hole — see [[Networking and Remote Access#DNS]]) |
| **Matter Server** | Support for the Matter/Thread smart home protocol |
| **Advanced SSH & Web Terminal** | SSH access to the HAOS box on port 2222 |
| **eufy-security-ws** | WebSocket bridge for Eufy camera/lock/doorbell integration |

The beauty of HAOS add-ons is that they're managed through the Home Assistant UI — install, configure, update, and monitor all from one place. No Docker commands, no SSH (unless you want to). It's the kind of simplicity that makes home automation actually *fun* instead of a chore.
