### Mounting external drives
If you want to use an external  drive, you'll need to mount it, and you'll probably want to make it permanent (so you don't need to keep mounting it over and over again).
1. Find the UUID of the target drive by using the `...` command and picking out the drive with the....... This is needed to identify which drive is being mounted.
2. Use the `fstab` command to access... (what does it do? what does fstab show?)
```
UUID=CAFC13A1FC13873B /mnt/external_drive ntfs-3g defaults,uid=1000,gid=1000,umask=000,dmask=027,fmask=137 0 0
```

### Securing /proc
This is a small but helpful security measure to......

As seen on github/imthenachoman/how-to-secure-a-linux-server.
1. Just enter the `...` command to......
```
proc     /proc     proc     defaults,hidepid=2     0     0
```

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
