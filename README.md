# Raspberry Pi Cluster for Dummies

> A practical guide to decoupling a saturated HomeLab running on a single Raspberry Pi into a two-node architecture, separating mission-critical services from heavy workloads.

This project documents the architectural shift from a single monolithic Raspberry Pi (1GB RAM) struggling with I/O Wait and ZRAM saturation, to a distributed two-node setup. It separates core infrastructure (DNS, Security, Home Automation) from media processing and storage, ensuring network stability and high availability.

## Features

- **Decoupled Workloads:** Isolates critical services (Pi-hole, Unbound, Home Assistant) from heavy tasks (Jellyfin, Frigate, Transmission).
- **Extreme Privacy DNS:** Implementation of Unbound as a recursive DNS resolver upstream for Pi-hole.
- **Tailscale Exit Node:** Secure global access and ad-blocking on mobile devices via Tailscale.
- **Automated Media Stack:** "Zero-clicks" media environment with Jellyfin, Transmission, Prowlarr, and native automated subtitles.
- **Network Monitoring & Alerts:** NetAlertX on Node 1 scans the LAN and pushes a phone notification (ntfy) when an unknown device joins the Wi-Fi.
- **Automated Backups & Updates:** Automated daily backups via Tailscale and Rclone, and unattended updates via Watchtower.

## Architecture

The cluster consists of two Raspberry Pi nodes communicating over a Tailscale VPN (`100.x.x.x`):

- **Node 1 (The Brain):** Handles mission-critical services requiring high availability (Pi-hole, Unbound, Home Assistant, Vaultwarden, CrowdSec, NetAlertX).
- **Node 2 (Storage):** Shares the external 1TB SSD (Samba, Filebrowser, Scrutiny) and stores every node's restic backups.
- **Media server (laptop):** The media stack (Jellyfin, Seerr, Radarr/Sonarr, Prowlarr, Transmission, Bazarr), books and personal apps moved here once they outgrew the Pis.

📘 **Full walkthrough of how everything fits together (networking, DNS, tunnels, services, backups, monitoring):** [docs/homelab-guide.md](docs/homelab-guide.md)

## Tech Stack

- **Hardware:** Raspberry Pi (1GB RAM) x 2, External USB SSD.
- **Networking:** Pi-hole, Unbound, Tailscale.
- **Security & Monitoring:** CrowdSec, NetAlertX, ntfy.
- **Services:** Docker, Dockge, Home Assistant, Jellyfin, Transmission, Prowlarr, Vaultwarden.
- **Automation:** Watchtower, Subliminal, Cron, Rsync, Rclone.

## Getting Started

### Prerequisites

- Two Raspberry Pi devices (or similar SBCs).
- Docker and Docker Compose installed on both nodes.
- A Tailscale account.

### Installation

1. **Node 1 Setup:**
   Deploy the core services using Docker Compose. Install Unbound and configure Pi-hole to use `127.0.0.1#5335`.
2. **Node 2 Setup:**
   Mount the external SSD via `/etc/fstab`. Deploy the media stack via Dockge.
3. **Networking:**
   Install Tailscale on both nodes and configure Node 1 as an exit node (`--advertise-exit-node`).

## Usage

- **Media Management:** Access Jellyfin and Transmission via the Node 2 Tailscale IP. Files can be managed via Samba.
- **Network Administration:** Access Pi-hole and Home Assistant via the Node 1 Tailscale IP.
- **Network Monitoring:** Open NetAlertX at `http://<node1-tailscale-ip>:20211` (password protected); alerts arrive on the phone through the ntfy app. Setup, gotchas and why there is no Suricata IDS: [docs/network-monitoring.md](docs/network-monitoring.md).
- **Subtitles & Backups:** Scheduled automatically via cron scripts configured in the system.

## License

This project is licensed under the MIT License.
