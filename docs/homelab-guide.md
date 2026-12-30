# How the Whole HomeLab Works

This guide explains the complete HomeLab as it runs today: the role of each machine, how traffic flows, how services reach the internet, and how the whole thing is backed up and monitored. Follow it in order to build a similar setup.

> **Where it came from.** The project started as a single 1 GB Raspberry Pi running everything. It became saturated (I/O wait, ZRAM full), so it was split into two Pis (see the [README](../README.md)). Later the media stack outgrew the Pis too and moved to an old laptop. Each machine now does what its hardware is good at.

---

## 1. The big picture

```
                    Internet
                       │
          ┌────────────┴─────────────┐
          │ Cloudflare Tunnel        │  public web apps (outbound only,
          │ Tailscale Funnel         │  no ports opened on the router)
          └────────────┬─────────────┘
                       │
   ISP router (fiber + Wi-Fi) ── LAN 192.168.1.0/24 ── phones, TVs, IoT
        │            │              │
   ┌────┴────┐  ┌────┴────┐   ┌─────┴──────┐   ┌────────────┐
   │ Node 1  │  │ Node 2  │   │ Media      │   │ Desktop /  │
   │ "Brain" │  │ Storage │   │ server     │   │ workstation│
   │ Pi 1 GB │  │ Pi 3    │   │ laptop     │   │            │
   └─────────┘  └─────────┘   └────────────┘   └────────────┘
        ╲             │              │               ╱
         ╲──────── Tailscale mesh VPN (100.x.x.x) ──╱
                (every node talks to every node,
                 also from mobile data)
```

| Machine | Hardware | Job | Why there |
|---|---|---|---|
| **Node 1 — Brain** | Raspberry Pi, 1 GB RAM | DNS, ad blocking, home automation, dashboard, network monitoring | Small, always on, low power: ideal for services that must never go down |
| **Node 2 — Storage** | Raspberry Pi 3 + 1 TB USB SSD | File storage (Samba), disk health, backup target | The SSD is shared by everything; the Pi only has to serve files |
| **Media server** | Old laptop (Ryzen, 16 GB RAM, GPU with VAAPI) | Jellyfin, the download automation, books, password manager, voice assistant, monitoring | Transcoding and 20+ containers need real CPU and RAM |
| **Workstation** | Desktop PC | Development, local LLMs, management | Not a server; it only connects to the others |

**Rule of thumb:** a slow or broken media server must never take DNS down with it. That is why the critical services live on Node 1 and nothing heavy runs there.

---

## 2. Networking

### 2.1 The LAN

The ISP router does three jobs: fiber modem, Wi-Fi and DHCP. Every server has a **fixed IP**, either a DHCP reservation on the router or a static netplan config, so bookmarks and configs never break.

The media laptop has two links:
- **5 GHz Wi-Fi** as the main connection (~40 MB/s).
- **USB Ethernet** as the backup and for Wake-on-LAN, set with a higher route metric. Wake-on-LAN over Wi-Fi is not reliable, which matters on a laptop without a battery.

### 2.2 DNS: Pi-hole + Unbound (Node 1)

```
device ──DNS──▶ Pi-hole (blocks ads/trackers) ──▶ Unbound 127.0.0.1#5335 ──▶ root servers
```

1. The router's DHCP hands out **Node 1** as the only DNS server, so every device uses it without being configured.
2. **Pi-hole** runs natively (not in Docker) and drops queries for ads and trackers. It uses about 8 blocklists with ~3.7 million domains.
3. **Unbound** resolves the allowed queries recursively, straight from the root servers. No Google or Cloudflare DNS sees your browsing.
4. Set Pi-hole's *Listening mode* to **"Permit all origins"**. Otherwise it ignores queries that arrive through Tailscale.

### 2.3 Tailscale: the private network that follows you

Tailscale is installed on **every** machine and on the phones. It creates an encrypted mesh with `100.x.x.x` addresses that work the same at home and on mobile data.

- **Admin access:** SSH, dashboards and *arr apps are reached through their Tailscale IP only. Many containers are published on that IP and not on the LAN, for example `100.x.x.x:7878:7878`. A device on the Wi-Fi can't open them.
- **Exit node:** Node 1 advertises itself (`tailscale up --advertise-exit-node`). When the phone uses it on mobile data, all its traffic goes through home and gets **Pi-hole ad blocking everywhere**.
- **DNS for the tailnet:** in the Tailscale admin console, set Node 1's Tailscale IP as the global nameserver.

### 2.4 Publishing to the internet without opening ports

The router has **no port forwarding at all**. Public services go out through outbound-only tunnels:

| Tool | Used for | How it works |
|---|---|---|
| **Cloudflare Tunnel** (`cloudflared` on the media laptop) | Portfolio website, Jellyfin, Seerr (requests), Kavita (books) | `cloudflared` opens a connection to Cloudflare, and Cloudflare routes `app.example.com` to `http://localhost:PORT`. TLS is handled at the edge. |
| **Tailscale Funnel** | Vaultwarden (password manager) | Publishes one local port under the machine's `*.ts.net` name with an automatic certificate |

Example `/etc/cloudflared/config.yml`:

```yaml
tunnel: <tunnel-id>
credentials-file: /etc/cloudflared/<tunnel-id>.json
ingress:
  - hostname: example.com
    service: http://localhost:8086
  - hostname: media.example.com
    service: http://localhost:8096
  - service: http_status:404        # always end with a catch-all
```

> Anything published through a tunnel is reachable by **anyone**. Use strong unique passwords and 2FA, disable sign-ups (`SIGNUPS_ALLOWED=false` in Vaultwarden), and remove hostnames whose service no longer exists (they return 502).

---

## 3. Node 1 — The Brain

| Service | Runs as | Port | Purpose |
|---|---|---|---|
| Pi-hole | native | 53, 80 | DNS + ad blocking |
| Unbound | native | 5335 (localhost) | Recursive resolver |
| Home Assistant | Docker, `network_mode: host` | 8123 | Lights, robot vacuum, cat feeder, schedules |
| Homepage | Docker | 3000 | Start page with links and status of every service |
| CrowdSec + firewall bouncer | native | — | Reads logs, bans attacking IPs |
| NetAlertX | Docker, `network_mode: host` | 20211 | New-device alerts ([guide](network-monitoring.md)) |
| Tailscale | native | — | VPN + exit node |

**Home Assistant** needs host networking so it can discover devices on the LAN. Smart bulbs, for example, are controlled over UDP on the local network. Automations live in `config/automations.yaml`. Keep a dated backup before editing (`automations.yaml.bak-YYYYMMDD`).

**Memory is the limit.** With 1 GB of RAM, check `free -m` before adding anything. Each container has to justify its ~100-200 MB.

**Power:** if `vcgencmd get_throttled` returns anything other than `0x0`, the Pi is under-volted. Use the official power supply and a short, thick cable. Under-voltage corrupts SD cards.

---

## 4. Node 2 — Storage

| Service | Port | Purpose |
|---|---|---|
| Samba | 445 | Shares the 1 TB SSD (`/srv/media`) |
| Filebrowser | 8085 | Web file manager |
| Scrutiny | 8080 | SMART health of the SSD, with alerts |
| SFTP (sshd) | 22 | Destination of every restic backup |

The SSD is mounted through `/etc/fstab` by UUID, with `nofail`, so the Pi still boots if the disk is missing:

```fstab
UUID=<ssd-uuid>  /srv/media  ext4  defaults,noatime,nofail  0  2   # example
```

The media laptop mounts the share over CIFS. `x-systemd.automount` mounts it on first access, so Docker never starts before the share is available:

```fstab
//<node2-ip>/media  /mnt/media  cifs  credentials=/root/.smbcredentials,uid=1000,gid=1000,iocharset=utf8,noperm,cache=loose,actimeo=600,_netdev,nofail,x-systemd.automount  0  0
```

> **Know your bottleneck.** A Pi 3 has 100 Mbps Ethernet: about 10 MB/s in practice. That is enough to stream and to store backups, but not enough for a download client or Jellyfin to work from that disk. That is why the media stack moved to the laptop.

**Keep 10% free.** When the SSD filled up to 100%, restic died while creating its lock file, and the error message suggested the repository was corrupt. It was not. **When a backup fails, check free space and permissions on the destination before anything else.**

---

## 5. The media server

All the apps are Docker Compose stacks under `~/docker/stacks/<name>/compose.yaml`, managed with **Dockge** (port 5001).

### 5.1 The "zero clicks" media pipeline

```
 Seerr (request a movie/show)
   │
   ▼
 Radarr (movies) / Sonarr (series) ──search──▶ Prowlarr (indexers)
   │                                                  │
   └───────────── send to ──▶ Transmission ◀──────────┘
                                   │ download finished
                                   ▼
                  Radarr/Sonarr rename + move to the library
                                   │
                     Bazarr fetches subtitles
                                   ▼
                     Jellyfin (watch on TV / phone / web)
```

- Every app shares one Docker network (`media-net`), so they reach each other by container name (`http://radarr:7878`) instead of by IP. That survives IP changes.
- **Use the same paths in every container** (`/data/downloads`, `/data/movies`, `/data/series`). Then a finished download is *moved*, not copied, and Radarr's paths match what Jellyfin sees.
- Transmission has a global download speed limit so streaming never stutters.
- Jellyfin uses the laptop GPU for hardware transcoding (`/dev/dri/renderD128` + `group_add` of the `render` group).

### 5.2 Books

| App | Purpose |
|---|---|
| Kavita | Ebooks and manga, published through the tunnel |
| Audiobookshelf | Audiobooks and podcasts |
| Readarr | Automates ebook downloads, the way Radarr does for movies |

### 5.3 Everything else

| App | Purpose |
|---|---|
| Vaultwarden | Self-hosted Bitwarden-compatible password manager (via Tailscale Funnel) |
| Actual Budget | Personal finance |
| Uptime Kuma | Pings every service and alerts when one goes down |
| CouchDB | Sync backend for Obsidian (Self-hosted LiveSync), tailnet only |
| Wyoming Whisper / Piper / openWakeWord | Local speech-to-text, text-to-speech and wake word for the Home Assistant voice assistant |
| Caddy | Serves the portfolio website and acts as a small reverse proxy |
| homelab-dash | Custom status dashboard |

### 5.4 Hardening the laptop

- **SSH with keys only** (`PasswordAuthentication no`) and **fail2ban**.
- **UFW**: deny incoming by default, allow the LAN and `100.64.0.0/10` (Tailscale) only where needed.
- **Docker bypasses UFW.** Published ports skip UFW rules. Either bind ports to the Tailscale IP or `127.0.0.1`, or filter in the `DOCKER-USER` iptables chain.
- **unattended-upgrades** for security patches. Reboot when a new kernel is waiting.

---

## 6. Backups (restic → Node 2)

Every node runs a **systemd timer** every night that backs up its configs and data with **restic** to a repository on Node 2's SSD over SFTP:

```
Node 1  ──┐
Node 2  ──┼──restic over SFTP (dedicated SSH key)──▶  Node 2 SSD: /srv/media/backups/restic/<node>
Media   ──┘
```

```ini
# /etc/systemd/system/restic-homelab.timer
[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true
RandomizedDelaySec=15m

[Install]
WantedBy=timers.target
```

- The script **briefly stops containers that use SQLite** (Jellyfin, Uptime Kuma), takes the snapshot and starts them again with a `trap`, so it never copies a database mid-write. The 5-second nightly restart is expected.
- Each snapshot is tagged with its node (`--tag laptop`). Retention: `restic forget --keep-daily 14 --keep-weekly 8 --keep-monthly 12 --prune`.
- Use a **dedicated SSH key** for the backup user, not your personal one.
- **Test a restore** once in a while: `restic restore latest --target /tmp/restore-test`.

> Backups that live in the same house are not off-site. For important data, also copy the repository to a cloud bucket (rclone/restic support B2, S3, Google Drive).

---

## 7. Monitoring: how you find out something is wrong

| Layer | Tool | Alerts on |
|---|---|---|
| Services up/down | Uptime Kuma | HTTP/TCP checks of every app |
| Disk health | Scrutiny | SMART errors on the SSD |
| Network | NetAlertX + ntfy | New or offline devices |
| Attacks | CrowdSec | Brute force and scans; bans the attacking IPs |
| At a glance | Homepage / homelab-dash | Status widgets |

---

## 8. Day-to-day operations

| Task | How |
|---|---|
| Update a stack | `docker compose pull && docker compose up -d` in its folder, or "Update" in Dockge |
| Find what holds a port | `sudo ss -tlnp \| grep :PORT` |
| A service won't start | `docker logs --tail 50 <name>` / `journalctl -u <unit> -n 50` |
| Clean up disk | `docker system prune` (review first what it removes) |
| Wake the laptop | Wake-on-LAN magic packet to the USB Ethernet MAC from any node |
| Edit a config | Copy to `file.bak-YYYYMMDD` first |

## 9. Lessons learned

1. **Separate critical from heavy.** DNS on a box that also transcodes video goes down with it.
2. **Find the real bottleneck before buying hardware.** Slow downloads turned out to be a 100 Mbps USB adapter, not the Pi and not the internet.
3. **Ghost processes.** After a crash, an old process can still hold the port and the new service loops forever. Check `ss -tlnp` before assuming a config bug.
4. **Mixing absolute symlinks with two-way sync** (`rsync -a`) creates self-referencing links. Use `rsync -L`.
5. **Docker ignores UFW.** Bind to the Tailscale IP or filter in `DOCKER-USER`.
6. **Never port-forward.** Tunnels give you HTTPS and hide your home IP.
7. **One password everywhere is a single point of failure.** Use a password manager, SSH keys and a different secret for each service.
