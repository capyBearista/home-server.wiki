#### fstab
- make external hard drive mount permanent
```
UUID=CAFC13A1FC13873B /mnt/external_drive ntfs-3g defaults,uid=1000,gid=1000,umask=000,dmask=027,fmask=137 0 0
```
- securing /proc, as seen on github/imthenachoman/how-to-secure-a-linux-server
```
proc     /proc     proc     defaults,hidepid=2     0     0
```
#### Setting Static IP
**...in the router**
*(Add MAC to DHCP pool...)*

**...within the server**
Add to or change the contents of the .yaml configuration file located in the /etc/netplan/ directory.

/etc/netplan/50-cloud-init.yaml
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

#### UFW settings...
