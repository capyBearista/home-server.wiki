### Mounting external drives
If you want to use an external  drive, you'll need to mount it, and you'll probably want to make it permanent (so you don't need to keep mounting it over and over again).
1. Find the UUID of the target drive by using the `lsblk -f` or `blkid` command and picking out the drive with the correct size and filesystem. This is needed to identify which drive is being mounted.
2. Use the `/etc/fstab` file to configure automatic mounting at boot. `fstab` lists all the disks and partitions the system should mount, and how to mount them. Editing this file lets you set up permanent mounts.
```
UUID=CAFC13A1FC13873B /mnt/external_drive ntfs-3g defaults,uid=1000,gid=1000,umask=000,dmask=027,fmask=137 0 0
```
*After editing fstab, you can run `sudo mount -a` to test if your changes work without rebooting.*

### Securing /proc
This is a small but helpful security measure to hide process details from other users on the system, making it harder for a potential attacker to gather information.

As seen on github/imthenachoman/how-to-secure-a-linux-server.
1. Just add the following line to your `/etc/fstab` file to restrict access to /proc:
```
proc     /proc     proc     defaults,hidepid=2     0     0
```
Then remount /proc with `sudo mount -o remount /proc` for the change to take effect immediately.

### Setting a static IP
Setting a static IP for your server is an extremely important step! It makes sure your server is always reachable at the same address on your network.

**Via router configuration (Recommended)**
Assign your server a static IP via your router (the most reliable way for home networks), you need to add your server's MAC address to the router's DHCP reservation or static lease table. This tells the router to always give your server the same IP address.

1. **Find your server's MAC address:**  
   On your server, run `ip link` or `ifconfig` and look for a line like `link/ether 00:11:22:33:44:55`. That's your server's MAC address.
2. **Log in to your router's admin interface:**  
   This is usually done by entering your router's IP (often `192.168.0.1` or `10.0.0.1`) into a web browser.
3. **Locate the DHCP or LAN settings:**  
   Look for a section called "DHCP Reservation," "Static Leases," or similar.
4. **Add a new reservation:**  
   Enter your server's MAC address and the IP address you want to assign (e.g., `10.0.0.20`). Save or apply the changes.
5. **Reboot your server or renew its DHCP lease:**  
   This ensures it receives the new static IP from the router.

*This method ensures your server always gets the same IP, even after reboots or power outages, and avoids potential conflicts with other devices on your network.*

**Via server configuration**
Add to or change the contents of the .yaml configuration file located in the /etc/netplan/ directory.

For me, I had to edit a file named `50-cloud-init.yaml` as I am using "networkd" (as opposed to "NetworkManager" as the renderer...).
```
network:
  version: 2
  renderer: networkd     # network interface config manager
  ethernets:
    enx000000000000:     # interface name (run `ip link` to find yours)
      addresses:         # static IP
        - 10.0.0.20/22
      nameservers:       # DNS
        addresses: [1.1.1.1, 1.0.0.1]
      routes:
        - to: default    # router address
          via: 10.0.0.1
```
- based off available examples at netplan.io/examples

*An example netplan config file is also available in the [repo](https://github.com/your-username/home-server).*

### Switching the default editor to nano
If you're new to Linux, you might be confused as to how to navigate the default editor, Vim (🤢). Don't get me wrong; it's powerful, but it can be confusing if you haven't used it before. I recommend switching your default editor to nano, which is much more beginner-friendly.

To set nano as your default editor, run:
```
sudo update-alternatives --config editor
```
You'll see a list of available editors. Enter the number for nano and press Enter.

Alternatively, you can set it just for your user by adding this to your `~/.bashrc` or `~/.profile`:
```
export EDITOR=nano
```
Then reload your shell or log out and back in.

*Now, whenever you run commands like `sudo crontab -e` or `git commit`, you'll get nano instead of Vim!*

### Setting up the firewall
UFW (Uncomplicated Firewall) is a simple way to manage firewall rules on Ubuntu. It helps you control which network traffic is allowed in and out of your server.

To get started, enable UFW:
```
sudo ufw enable
```

Allow SSH (so you don't lock yourself out!):
```
sudo ufw allow ssh
```

Allow other common ports as needed:
- **HTTP & HTTPS (reverse proxy):**
  ```
  sudo ufw allow 80/tcp
  sudo ufw allow 443/tcp
  ```
- **Jellyfin** (optional if using a reverse proxy)**:**
  ```
  sudo ufw allow 8096/tcp
  ```
- **Minecraft:**
  ```
  sudo ufw allow 25565/tcp
  ```
- **Samba (file sharing):**
  ```
  sudo ufw allow 139/tcp
  sudo ufw allow 445/tcp
  ```
- **Syncthing:**
  ```
  sudo ufw allow 8384/tcp
  ```

You can also restrict access to certain IPs. For example, making Webmin only accessible over Tailscale:
```
sudo ufw allow from 100.0.0.0/8 to any port 10000 proto tcp
```

Or allowing Docker-internal traffic only from your Docker network:
```
sudo ufw allow from 172.23.0.0/16 to any port 8080 proto tcp
```

To see all current rules:
```
sudo ufw status
```

To deny a port (for example, block incoming SMTP):
```
sudo ufw deny 25/tcp
```

*Always double-check your rules before enabling UFW, especially if you're connected over SSH!*

I also use **CrowdSec** alongside UFW for active threat detection and blocking — see [[Services and Tools#CrowdSec]].

### Systemd Timers
Systemd timers are a modern alternative to cron jobs for scheduling tasks. They're built into systemd (which Ubuntu uses), give you better logging, and can handle dependencies and failure recovery.

I use timers for several automated tasks:

| Timer | Frequency | What it does |
|:---|:---|:---|
| `paperless-backup.timer` | Daily | Automated Paperless-ngx data backup |
| `crowdsec-hubupdate.timer` | Daily | Updates CrowdSec threat intelligence |
| `certbot.timer` | ~2x daily | SSL certificate renewal checks |
| `dailyaidecheck.timer` | Daily | AIDE file integrity check (intrusion detection) |
| `chkrootkit.timer` | Daily | Rootkit detection scan |
| `fstrim.timer` | Weekly | SSD TRIM maintenance |

To create a timer, you need two files: a `.service` file (what to run) and a `.timer` file (when to run it). Here's a simple example:

**`/etc/systemd/system/my-backup.service`**
```
[Unit]
Description=My Backup Script

[Service]
Type=oneshot
ExecStart=/path/to/your/backup-script.sh
```

**`/etc/systemd/system/my-backup.timer`**
```
[Unit]
Description=Run my backup daily

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

Then enable and start the timer:
```
sudo systemctl enable --now my-backup.timer
```

To check when your timers last ran and when they'll run next:
```
systemctl list-timers
```

*I still use cron for a couple of things (DuckDNS updates and the daily git backup), but systemd timers are my go-to for anything new.*
