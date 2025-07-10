### Uptime
- Current uptime: Run `uptime` or `who -b` to see how long the server has been running since the last reboot.
  - Example: `up 12 days, 4:32`

### Resource Usage
- **CPU & RAM:**
  - Use `htop` or `top` for live stats.
  - Example: CPU usage hovers around 10-20% most of the time, RAM usage ~3GB/16GB.
- **Disk Usage:**
  - `df -h` shows disk space. Example:
    ```
    Filesystem      Size  Used Avail Use% Mounted on
    /dev/sda1      512G   40G  450G   9% /
    /dev/sdb1      1.8T  900G  900G  50% /mnt/external_drive
    ```

### Network Stats
- **Current IP:** 192.168.0.100 (static)
- **Speed:** Gigabit Ethernet (wired)
- **Data usage:** Use `vnstat` or your router's UI to track total upload/download.
- **Accessible Services**
	- Immich: port 2283
	- Jellyfin: port 8096
	- Minecraft: port 25565
	- Webmin: port 10000
	- Portainer: port 9443
	- Pi-Hole: 192.168.0.200
<br>*It's important to know what ports are already in use to prevent conflicts between services when setting them up!*

### Backup Status
- **Last backup:** Check logs for the latest rsync run (see cron job in [[Services and Tools]]).
- **Backup location:** /mnt/external_drive/horizon_backup/
- **Backup size:** Use `du -sh /mnt/external_drive/horizon_backup/` to check total size.

### System Load
- `uptime` also shows load averages (1, 5, 15 min):
  - Example: `load average: 0.12, 0.18, 0.15`

### Temperature
- Use `sensors` (from the `lm-sensors` package) to check CPU temps.
  - Example: CPU temp ~45°C idle, ~65°C under load.

---

*For more detailed monitoring, see the dashboards in Webmin and Portainer.*