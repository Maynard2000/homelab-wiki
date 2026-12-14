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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD persistently |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web service |
| `sandbox_nginx.yml` | Dockerised Nginx reverse proxy |

### Services & Ports

| Service | Port | Unit / Method |
|---|---|---|
| Nginx (Docker) | `8088` | `nginx_sandbox` container |
| EE Kanban Web | `8088` | `ee-kanban-web.service` |
| Samba (`smbd`) | — | `smbd.service` |
| Docker | — | `docker.service` |

> **Note:** Both Nginx and EE Kanban web bind host port `8088`. Only one can be active at a time; they serve different purposes and are not meant to run simultaneously.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only, no guest access
- **Permissions:** `0664` file / `0775` directory masks

### Docker & Overlayroot Interaction

Because the root filesystem is read-only, enabling services requires writing into the **base image** via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures systemd unit symlinks persist across reboots in the underlying read-only rootfs.

### EE Kanban Web Service

A lightweight Python HTTP server serves static Kanban HTML files:

- **Unit:** `ee-kanban-web.service`
- **Working directory:** `/srv/ee-workspace/web`
- **ExecStart:** `python3 -m http.server 8088`
- **Restart policy:** `always`
- **User:** `maynard`

### Nginx Container

The `sandbox_nginx.yml` playbook deploys an Alpine-based Nginx container:

- **Image:** `nginx:alpine`
- **Container name:** `nginx_sandbox`
- **Port mapping:** `8088:80`
- **Restart policy:** `unless-stopped`
- **Verification:** HTTP 200 check on `:8088` with 10 retries

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key File Locations

| Path | Purpose |
|---|---|
| `/etc/overlayroot.conf` | Overlay mode config |
| `/boot/firmware/cmdline.txt` | Kernel boot params + USB quirk |
| `/etc/fstab` | SSD mount (persisted in base) |
| `/mnt/ssd` | Persistent data directory |
| `/srv/ee-workspace` | Samba + Kanban workspace |

### Drift Status

The node reports **zero drift** — all defined roles match detected state. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel to prepare the real root before boot. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that overrides default USB device behaviour to fix enumeration or compatibility issues. |
| **fstab** | `/etc/fstab` — the file listing filesystems to mount at boot. |
| **systemd** | The init system and service manager used by modern Linux distributions. |
| **Samba / smbd** | Software providing file sharing over SMB/CIFS protocol (Windows-compatible network shares). |
| **Nginx** | A high-performance web server and reverse proxy. |
| **Docker** | A platform for running applications in isolated containers. |
| **drift** | The difference between declared intent (defined) and observed reality (detected). |
| **Ansible playbook** | A YAML file defining automation tasks executed against target hosts. |
| **overlayroot-chroot** | A command that enters the underlying read-only base filesystem, allowing persistent changes despite the overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:35 AM EST.*
