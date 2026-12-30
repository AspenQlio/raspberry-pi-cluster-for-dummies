# Network Monitoring on Node 1 (NetAlertX + ntfy)

Node 1 (The Brain) also watches the home network: it scans the LAN every 5 minutes and sends a push notification to the phone when a new device joins the Wi-Fi or a known device goes offline.

- **NetAlertX** discovers devices with ARP scans and keeps their history.
- **ntfy** delivers the alerts to the phone. No account is needed.
- **CrowdSec**, already running on Node 1, does a different job: it reads the Pi's own service logs and bans attacking IPs. The two tools complement each other.

## Deploy

`/home/<user>/docker/netalertx/docker-compose.yml`:

```yaml
services:
  netalertx:
    container_name: netalertx
    image: ghcr.io/netalertx/netalertx:latest
    network_mode: host          # required for ARP scanning
    read_only: true
    cap_drop: [ALL]
    cap_add: [NET_ADMIN, NET_RAW, NET_BIND_SERVICE, CHOWN, SETUID, SETGID]
    # NOTE: the upstream compose sets net.ipv4.conf.all.arp_* sysctls here.
    # With network_mode: host, runc refuses them and the container never starts
    # ("sysctl ... not allowed in host network namespace"). Scanning works without them.
    volumes:
      - type: volume
        source: netalertx_data
        target: /data
      - type: bind
        source: /etc/localtime
        target: /etc/localtime
        read_only: true
    tmpfs:
      - "/tmp:uid=20211,gid=20211,mode=1700,rw,noexec,nosuid,nodev,async,noatime,nodiratime"
    environment:
      LISTEN_ADDR: 0.0.0.0
      PORT: 20211               # web UI
      GRAPHQL_PORT: 20212
    mem_limit: 350m             # upstream reserves 1 GB; too much for a 1 GB Pi
    cpu_shares: 512
    pids_limit: 512
    logging:
      options: {max-size: "10m", max-file: "3"}
    restart: unless-stopped
volumes:
  netalertx_data:
```

```bash
sudo docker compose up -d
```

Before you deploy, check that nothing else uses ports 20211 and 20212. Pi-hole, Home Assistant and Homepage do not.

**On a 1 GB Pi:** NetAlertX uses about 140 MB of RAM. Raspberry Pi OS kernels usually boot without the memory cgroup, so Docker prints `Your kernel does not support memory limit capabilities` and ignores `mem_limit`. Nothing stops the container from using more than 350 MB, so watch `free -m` after the first scans.

## Post-install configuration

The settings live in the data volume: `/var/lib/docker/volumes/netalertx_netalertx_data/_data/config/app.conf`. Back up the file before you edit it, then run `docker restart netalertx`.

### 1. Scan only the LAN

On first boot NetAlertX adds every interface it finds to `SCAN_SUBNETS`, including the Docker bridges (`/16` each) and `tailscale0`. That is hundreds of thousands of addresses per scan. Keep only the LAN:

```ini
SCAN_SUBNETS=['192.168.1.0/24 --interface=eth0']
TIMEZONE='America/Santiago'
REPORT_DASHBOARD_URL='http://<node1-tailscale-ip>:20211'
```

The timezone defaults to `Europe/Berlin`. Set your own, or alert timestamps will be off.

### 2. Protect the web UI

The UI has no password by default. Any device on the Wi-Fi can open it and see the full device list. NetAlertX compares the **SHA-256 hash** of the password, so store the hash, not the plain text:

```bash
printf %s 'your-long-random-password' | sha256sum
```

```ini
SETPWD_enable_password=True
SETPWD_password='<sha256 hash>'
```

If you test the login form with `curl`, include the form's hidden `csrf_token` field. Without it, a correct password is also rejected.

### 3. Push alerts with ntfy

```ini
NTFY_RUN='on_notification'
NTFY_HOST='https://ntfy.sh'
NTFY_TOPIC='<long-random-topic>'
NTFY_USER=''
NTFY_PASSWORD=''
```

Generate a topic name that nobody can guess, such as `homelab-net-$(openssl rand -hex 10)`. Install the ntfy app on the phone and subscribe to that topic. To test delivery from the Pi:

```bash
curl -H "Title: NetAlertX ready" -d "Test alert" https://ntfy.sh/<topic>
```

> `ntfy.sh` is a public server: the topic name is the only secret, and alerts include device names and IPs. For more privacy, self-host ntfy on the cluster.

`NTFPRCS_INCLUDED_SECTIONS` controls the alert types (default: `new_devices`, `down_devices`, `events`). If offline alerts come too often, keep only `new_devices`.

## Why not Suricata (IDS)?

A popular setup runs **Suricata** on a Pi that receives a copy of all traffic from a switch's mirror port. This cluster does not run it, for three reasons:

1. **Hardware:** Node 1 has about 250 MB of free RAM, and Suricata with the full rule set will not fit. Node 2 (Pi 3) has 100 Mbps Ethernet and cannot keep up with a ~300 Mbps fiber link.
2. **Wi-Fi traffic does not cross the switch.** When the ISP router is also the Wi-Fi access point, wireless clients talk to the internet straight through the router. A mirror port only sees devices wired to that switch. If the ONT and the router are one device, there is no cable in between where a switch could go.
3. **What it would need:** a managed switch with port mirroring, plus a capture host with a Gigabit NIC (a 100 Mbps USB adapter is a bottleneck).

### Switches that do (and do not) mirror

| Model | Port mirroring | Notes |
|---|---|---|
| TP-Link **TL-SG105E** / TL-SG108E (Easy Smart) | Yes | Cheapest new option |
| Netgear GS305E, Zyxel GS1200-5 | Yes | Similar price |
| D-Link DGS-1100-06/ME | Yes (L2 managed) | Often sold used as ISP surplus; factory-reset it and ask for the power supply |
| TP-Link TL-SG105 (no **E**), LiteWave LS105G/LS1005G, Mercusys MS105GS | **No** | Unmanaged |

NetAlertX already covers the most useful part for a home network, alerting when an unknown device joins, and needs no extra hardware.
