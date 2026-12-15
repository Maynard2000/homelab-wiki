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

The sandbox runs containerised and native services for file sharing and web access:

| Service | Port | Type |
|---|---|---|
| Samba (`smbd`) | 445 | Native |
| Nginx (`nginx_sandbox`) | 8088→80 | Docker |
| EE Kanban Web | 8088 | systemd |

> **Note:** Both Nginx and EE Kanban Web target port **8088**. Only one can bind at a time; they are mutually exclusive on this node.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`. The share is browseable and writable.

### Docker Workloads

Docker is enabled inside the overlayroot base image via `overlayroot-chroot`. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped`, mapping host port 8088 to container port 80. A separate `ee-kanban` Docker Compose stack lives at `/mnt/ssd/ee-kanban` and is started via `enable_sandbox_services.yml`.

### Systemd: EE Kanban Web

A dedicated systemd unit `ee-kanban-web.service` serves static Kanban HTML files:

- **User:** `maynard`
- **WorkingDirectory:** `/srv/ee-workspace/web`
- **ExecStart:** `python3 -m http.server 8088`
- **Restart:** `always`
- **WantedBy:** `multi-user.target`

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Docker** and **smbd** start (enabled inside the base image).

### Key Deployment Commands

| Action | Command / Method |
|---|---|
| Persist fstab entry | `overlayroot-chroot` writes to base image |
| Enable services in base | `overlayroot-chroot systemctl enable` |
| Rebuild initramfs | `update-initramfs -u` (on overlayroot change) |
| Apply USB quirk | Edit `/boot/firmware/cmdline.txt`, reboot |

### Drift Status

The node reports **zero drift** — all three defined roles are detected as active. No services are formally registered in the node YAML (`services.defined: []`), meaning service state is managed entirely through playbooks rather than the profile registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; contents are lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel early in boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the system file listing filesystems to mount at boot. |
| **smbd** | The Samba daemon providing SMB/CIFS file-sharing services. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files. |
| **udev / quirk** | A kernel-level workaround for hardware that doesn't enumerate or behave correctly with default drivers. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:30 AM EST.*
