# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI/CD environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

### Immutable Root via Overlayroot

The root filesystem runs in **tmpfs overlay mode** (`tmpfs:size=1536m`). A read-only base image sits on the SD card, and a writable RAM-backed overlay is layered on top at boot. Any writes — package installs, config edits, file creation — vanish on reboot. To update the base OS, you disable the overlay (`-e overlay_mode=disabled`), reboot, patch, then re-enable it. The `overlayroot` package installs a hook into the initramfs so the overlay is active from the earliest boot stage.

### Persistent Storage: USB SSD

Because the root is ephemeral, persistent data lives on an externally attached USB SSD:

| Component | Detail |
|---|---|
| Device | ASMedia `174c:55aa` |
| Filesystem | ext4, label `ee-ssd` |
| Mount point | `/mnt/ssd` |
| Mount options | `defaults,noatime,nofail` |

A USB storage quirk (`usb-storage.quirks=174c:55aa:u`) is applied via `/boot/firmware/cmdline.txt` to ensure reliable device enumeration. The `nodiscard` flag on the ext4 format avoids TRIM commands over USB.

### Roles

The node carries three defined roles, all confirmed as detected with **zero drift**:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

---

## Configuration & Components

### Playbook Inventory

All sandbox configuration is managed through Ansible playbooks in `~/homelab-iac`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & persist USB SSD mount |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba persistently |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web service |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | Native, auth-gated |
| Docker | — | Native, persistent |

> **Note:** Both Nginx and EE Kanban web bind to port 8088 — they cannot run simultaneously. The Nginx container (`nginx:alpine`) is a lightweight reverse-proxy or static-content server. The EE Kanban web service uses `python3 -m http.server` to serve Kanban HTML from `/srv/ee-workspace/web`.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (no guest access)
- **Permissions:** `0664` files, `0775` directories

### Docker & overlayroot Interaction

Because the root filesystem is read-only, enabling services requires a special pattern. The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to write systemd enablement into the persistent base image:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures Docker and Samba survive reboots despite the immutable root. The `ee-kanban` Docker Compose stack is launched from `/mnt/ssd/ee-kanban` — the persistent SSD — so container state persists across reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on root
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (`LABEL=ee-ssd`)
4. **systemd** starts Docker, Samba, and `ee-kanban-web` services

### Key systemd Unit: `ee-kanban-web.service`

```ini
[Unit]
Description=EE Kanban Static Web Server
After=network.target

[Service]
User=maynard
WorkingDirectory=/srv/ee-workspace/web
ExecStart=/usr/bin/python3 -m http.server 8088
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbook Execution Order

For initial provisioning, run in sequence:

1. `sandbox-immutable.yml` — establish immutable root
2. `fix_sandbox_usb_quirk.yml` — USB quirk + reboot
3. `setup_sandbox_ssd.yml` — format & mount SSD
4. `enable_sandbox_services.yml` — Docker & Samba persistence
5. `deploy_ee_kanban_sandbox.yml` — Samba share + Kanban web
6. `sandbox_nginx.yml` — Nginx container (if replacing Kanban web)

### Drift Status

The node reports **zero drift** — all defined roles match detected state. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than the central inventory profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — non-volatile storage with no moving parts. |
| **ext4** | Fourth Extended Filesystem — a standard Linux filesystem. The `nodiscard` mount option disables TRIM, common for USB-attached drives. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, allowing internal garbage collection. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or driver issues. |
| **Samba / smbd** | An open-source implementation of SMB/CIFS networking protocols, allowing Linux machines to share files with Windows and other systems. `smbd` is the daemon. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Manages boot sequence and running services via unit files. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML configuration file. |
| **drift** | The difference between declared (defined) configuration and observed (detected) reality. Zero drift means the system matches its intended state. |
| **Ansible playbook** | A YAML file containing ordered tasks that Ansible executes on target hosts to configure or deploy software. |
| **overlayroot-chroot** | A command that enters the persistent base image's filesystem (bypassing the active overlay), allowing permanent changes to survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:49 PM EST.*
