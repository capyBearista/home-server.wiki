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
Setting a static IP for your server is quite an important step! I had 192.168.0.100 free, so I decided to allocate it to my server!
**...in the router**
*(Add MAC to DHCP pool...)*

**...within the server**
Add to or change the contents of the .yaml configuration file located in the /etc/netplan/ directory.

For me, I had to edit a file named `50-cloud-init.yaml` as I am using "networkd" (as opposed to "NetworkManager" as the renderer...).
```
network:
  version: 2
  renderer: networkd     # network interface config manager
  ethernets:
    enx000000001eb2:     # interface name
      addresses:         # static IP
        - 192.168.0.100/24
      nameservers:       # DNS
        addresses: [1.1.1.1, 1.0.0.1]
      routes:
        - to: default    # router address
          via: 192.168.0.1
```
- based off available examples at netplan.io/examples

### Setting up the firewall (UFW)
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
- **HTTP (web server):**
  ```
  sudo ufw allow 80/tcp
  ```
- **HTTPS (secure web server):**
  ```
  sudo ufw allow 443/tcp
  ```
- **Jellyfin (default):**
  ```
  sudo ufw allow 8096/tcp
  ```
- **Minecraft (default):**
  ```
  sudo ufw allow 25565/tcp
  ```
- **Pi-Hole web UI:**
  ```
  sudo ufw allow 80/tcp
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