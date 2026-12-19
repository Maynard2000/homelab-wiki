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
| Docker | — | Container runtime |
| Samba (`smbd`) | 445 | File share |
| Nginx (`nginx:alpine`) | 8088→80 | Container |
| EE Kanban Web | 8088 | systemd |

### Docker & Container Workloads

Docker is installed via `docker.io` and the user `maynard` is added to the `docker` group. Because the root is read-only, Docker and Samba are enabled inside the persistent base image using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

The Nginx container (`nginx_sandbox`) runs `nginx:alpine` with `restart_policy: unless-stopped`, mapped to host port **8088**. A separate `ee-kanban` compose stack is launched from `/mnt/ssd/ee-kanban` via `docker compose up -d`.

### Samba Share (EE Workspace)

An authenticated Samba share exposes `/srv/ee-workspace` for user `maynard` only (`guest ok = no`, `force user = maynard`). The share is writable with `create mask = 0664` and `directory mask = 0775`.

### EE Kanban Static Web Server

A dedicated systemd unit (`ee-kanban-web.service`) serves static Kanban HTML from `/srv/ee-workspace/web` using Python's built-in HTTP server on port **8088**. The unit runs as user `maynard` with `Restart=always` and is enabled at `multi-user.target`.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Docker** and **smbd** start (enabled in base image).
5. **ee-kanban-web.service** starts the static web server.

### Key Deployment Commands

| Action | Command |
|---|---|
| Apply immutable root | `ansible-playbook sandbox-immutable.yml` |
| Patch base OS | `-e overlay_mode=disabled`, reboot, patch, re-enable |
| Format SSD | `ansible-playbook setup_sandbox_ssd.yml` |
| Fix USB quirk | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Enable services | `ansible-playbook enable_sandbox_services.yml` |
| Deploy Nginx | `ansible-playbook sandbox_nginx.yml` |
| Deploy Kanban | `ansible-playbook deploy_ee_kanban_sandbox.yml` |

### fstab Persistence

The SSD mount is persisted inside the read-only base image by writing directly to `/etc/fstab` via `overlayroot-chroot`, ensuring the entry survives reboots:

```
LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2
```

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected reality. No services are formally defined in the profile (services are managed at the playbook level rather than declared in the node YAML).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel early in boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem, a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM tells SSDs which blocks are unused; `nodiscard` disables this, common over USB where TRIM is unreliable. |
| **USB quirk** | A kernel flag that forces a specific driver behavior for a USB device, fixing enumeration or compatibility issues. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **smbd** | The Samba daemon that handles SMB/CIFS file-sharing protocol requests. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot. |
| **drift** | The difference between declared (defined) configuration and observed (detected) reality on a node. |
| **compose** | Docker Compose — a tool for defining and running multi-container Docker applications via a YAML file. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:32 PM EST.*
