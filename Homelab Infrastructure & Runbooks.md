
## Self-Hosted Virtualized Homelab & Operational Runbooks

## Overview

This repository documents the architecture, deployment configurations, standard operating procedures (SOPs), and incident troubleshooting logs for my personal Linux and virtualization homelab.

## Architecture & Stack

- **Hypervisor:** Proxmox VE (Bare-metal on repurposed laptop hardware, 250 GB SSD)
- **Virtual Machines:** `ubuntusvr` (Ubuntu Server) — Primary Docker & application host
- **Containerization & Management:** Docker, CasaOS
- **Deployed Services:**
    - **Jellyfin** — Self-hosted media streaming server
    - **Audiobookshelf** — Audiobook and ebook/PDF library server
    - **FileBrowser** — Lightweight web-based file management
    - 
- **Administration & Tooling:** SSH (CLI / Termius), `systemd`, Obsidian (Documentation)

## Network & Service Inventory

| Service / Host                    | Internal IP / Port         | Storage / Volume Mapping                                                     | Notes                                               |
| --------------------------------- | -------------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------- |
| ***Proxmox VE Host***             | `192.168.100.5:8006`       | Local LVM / Thin Pool                                                        | Type-1 Hypervisor & VM Snapshots                    |
| ***Ubuntu Server (`ubuntusvr`)*** | `192.168.100.30:22`        | `/` (Root OS) + `/DATA`                                                      | Main application VM                                 |
| ***Audiobookshelf***              | `:13378`                   | `/DATA/Media/Audiobooks` → `/audiobooks`  <br>`/DATA/Media/Books` → `/books` | Separate libraries for audio vs. PDFs               |
| **FileBrowser**                   | `:8080` _(adjust to port)_ | `/DATA` → `/srv`                                                             | Direct web access to server storage                 |
| **Jellyfin**                      | `:8090`                    | `/DATA/Media/Movies`                                                         | Separate libraries for movies and Tv shows (series) |
## SOP-01: Adding New Containerized Services & Storage

1. Provision dedicated host directories under `/DATA/Media/` or `/DATA/AppData/` to keep application data separated from OS files.
2. Map host directories explicitly to container mount points via Docker volume configuration.
3. Verify container port bindings (`docker ps`) and test direct access via .


## Incident & Troubleshooting Logs

### INC-01: Post-Upgrade SSH Connection Refused

- **Date:** December 2026
- **Symptom:** `ssh lux@192.168.100.30` returned `Connection refused` immediately following an Ubuntu Server release upgrade.
- **Root Cause:** The temporary fallback SSH daemon (`port 1022`) closed after reboot, while `ssh.socket` and `ssh.service` remained inactive.
- **Resolution:**
    1. Accessed VM console via Proxmox VE web UI.
    2. Validated SSH daemon configuration syntax (`sudo sshd -t`).
    3. Enabled and started systemd socket activation (`sudo systemctl enable --now ssh.socket`).
    4. Verified listening socket on `0.0.0.0:22` via `sudo ss -tlnp | grep ssh`.

### INC-02: Containerized Media Library Not Detecting Host Files

- **Symptom:** Newly uploaded audiobooks and PDFs placed in `/DATA/Documents/` did not appear after library scans in Audiobookshelf.
- **Root Cause:** Container volume isolation prevented the application from reading unmapped host directories, and nested subfolder rules were required for proper indexing.
- **Resolution:**
    1. Reorganized media into dedicated host paths (`/DATA/Media/Audiobooks` and `/DATA/Media/Books`) with individual sub-folders per title.
    2. Updated Docker container bind mounts to map host paths to `/audiobooks` and `/books`.
    3. Triggered a full library rescan and verified indexing.



## Roadmap (Next Implementations)

- [ ] Configure WireGuard / Tailscale VPN for secure remote access outside LAN
- [ ] Deploy reverse proxy (Nginx Proxy Manager / Caddy) with SSL/TLS certificates for mobile HTTPS clients
- [ ] Migrate select services to standalone `docker-compose.yml` stacks
- [ ] Implement automated off-host backup scripts (`rsync` / Proxmox Backup)