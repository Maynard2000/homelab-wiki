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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd + Python HTTP |
| Samba (`smbd`) | — | Authenticated share |
| Docker | — | Container runtime |

The Nginx container (`nginx_sandbox`) maps host port **8088** to container port 80 using the `nginx:alpine` image with `restart_policy: unless-stopped`. The EE Kanban static web server (`ee-kanban-web.service`) also binds to port 8088 via `python3 -m http.server`, serving from `/srv/ee-workspace/web`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Docker & Service Persistence

Because the root filesystem is read-only, enabling services requires writing into the **base image** via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this mechanism to run `systemctl enable docker.service smbd.service` inside the persistent layer, then starts them in the active overlay. The EE Kanban Docker Compose stack is launched from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted in base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Enabled services** (Docker, smbd) start automatically.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format SSD, mount, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd in base, start in overlay |
| 5 | `sandbox_nginx.yml` | Pull & run Nginx container on port 8088 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba + Kanban web service |

### Systemd Units

The `ee-kanban-web.service` runs as user `maynard`, executes `/usr/bin/python3 -m http.server 8088` from `/srv/ee-workspace/web`, and is configured with `Restart=always` and `WantedBy=multi-user.target`.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles are detected, status is `active`, and no services are defined in the profile (services are managed entirely through playbooks rather than the node profile).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents vanish on reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection |
| **USB quirk** | A kernel flag that works around hardware-specific bugs in device enumeration or protocol handling |
| **fstab** | File System Table — `/etc/fstab` lists filesystems to mount at boot |
| **Samba (smbd)** | A service providing file sharing over the SMB/CIFS protocol, commonly used for cross-platform file access |
| **systemd** | The init system and service manager for modern Linux distributions |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines over SSH |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node |
| **Nginx** | A high-performance web server and reverse proxy, often run in lightweight containers |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:58 AM EST.*
