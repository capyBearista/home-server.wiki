Used [[Docker]] Compose quite heavily...
#### cron
- backing up /home/ to external drive using rsync
```
0 5 * * * rsync -aP /home/ /mnt/external_drive/horizon_backup/
```
#### Duck DNS
- ...
- ...
#### Immich
- Used Docker Compose
- Media is stored on external drive, databased stored on internal drive
#### Jellyfin
- Used Docker Compose
- Accessible through http://192.168.0.200/admin/
#### Lynis
- ...
- ...
#### Minecraft Server
- AMP Game Panel unnecessary
- Used Docker Compos
- Accessible through capybarista.duckdns.org:25565 or 192.168.0.100:25565
#### Pi-Hole
- Used Docker Compose
- Accessible through http://192.168.0.200/admin/
- Set up on IP address: 192.168.0.200
- Set up as primary DNS (**DHCP**) in router settings
	- Router is using 1.1.1.1 and 1.0.0.1 as primary and secondary DNS
#### Rootkit Hunter (rkhunter)
- ...
- ...
#### Samba
- ...
- ...
#### Webmin
- ...
- ...
