## Uptime
- Current uptime: Run `uptime` or `who -b` to see how long the server has been running since the last reboot.
  - Example: `up 12 days, 4:32`

## Resource Usage
- **CPU & RAM:**
  - Use `htop`, `btop`, or `top` for live stats.
  - Example: CPU usage hovers around 10-20% most of the time, RAM usage ~3GB/16GB.
- **Disk Usage:**
  - `df -h` shows disk space. Example:
    ```
    Filesystem      Size  Used Avail Use% Mounted on
    /dev/sda1      512G   40G  450G   9% /
    /dev/sdb1      1.8T  900G  900G  50% /mnt/external_drive
    ```

## Network Stats
- **LAN IP:** `10.0.0.20/22` (static — see [[Configuration and Settings#Setting-a-static-IP]])
- **Tailscale IP:** `100.x.x.x` (see [[Networking and Remote Access#Tailscale]])
- **Speed:** Gigabit Ethernet (wired)
- **Data usage:** Use `vnstat` or your router's UI to track total upload/download.
- **Accessible Services:**

| Service | Port | Access |
|:---|:---|:---|
| NPMplus (HTTP/HTTPS) | 80, 443 | External (reverse proxy) |
| Jellyfin | 8096 | Via reverse proxy |
| Immich | 2283 | Via reverse proxy |
| Paperless-ngx | 8010 | Via reverse proxy |
| n8n | 5678 (internal) | Via reverse proxy |
| Plausible CE | 8001 | Via reverse proxy |
| ConvertX | 3000 | Via reverse proxy |
| Uptime Kuma | 3001 | LAN only |
| Portainer | 9443 | LAN only |
| Syncthing Web UI | 8384 | LAN only |
| NPMplus Admin | 81 | LAN only |
| Webmin | 10000 | Tailscale only |
| Backrest | 9898 | LAN only |
| Changedetection | 5000 | LAN only |
| Hypermind | 3002 | LAN/External |
| Minecraft Java | 25565 | External |
| Minecraft Bedrock | 25566, 19132 | External |

<br>*It's important to know what ports are already in use to prevent conflicts between services when setting them up!*

## Backup Status
- **Paperless-ngx:** Daily backup via systemd timer — rsyncs the data volume and dumps the database to the external drive. Keeps 7 days of SQL backups.
- **Git backup:** Daily cron job (5AM) commits and pushes changes in the home directory to a private GitHub repo.
- **Backrest:** Manages backups of the home directory to the external drive. A pre-backup script dumps all databases (Paperless, Immich, NPMplus, Tandoor) to SQL files first.
- **Backup location:** `/mnt/external_drive/` (external USB HDD)
- **Backup size:** Use `du -sh /mnt/external_drive/` to check total size.

## System Load
- `uptime` also shows load averages (1, 5, 15 min):
  - Example: `load average: 0.12, 0.18, 0.15`

## Temperature
- Use `sensors` (from the `lm-sensors` package) to check CPU temps.
  - Example: CPU temp ~45°C idle, ~65°C under load.

---

*For more detailed monitoring, check out Webmin, Portainer, and Uptime Kuma — all accessible from the LAN.*
