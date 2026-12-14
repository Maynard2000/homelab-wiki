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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Working Inside the Immutable Root

Because the root resets on reboot, persistent configuration changes must be written into the **base image** using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes systemd enable symlinks into the read-only base layer so services survive reboots. The same technique is used in `setup_sandbox_ssd.yml` to persist the `/etc/fstab` entry for the SSD mount.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted in base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `/etc/systemd/system/` | `network.target` |
| `smbd.service` | system default | enabled via overlayroot-chroot |
| `docker.service` | system default | enabled via overlayroot-chroot |

The `ee-kanban-web.service` runs as user `maynard`, serves from `/srv/ee-workspace/web` on port 8088, and restarts on failure (`Restart=always`).

### Nginx Container Deployment

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container named `nginx_sandbox` with `restart_policy: unless-stopped`, mapping host port 8088 to container port 80. It includes a verification loop (10 retries, 2s delay) that confirms HTTP 200 before reporting success.

### Operational Notes

- **No drift**: The node's defined state matches detected state perfectly — all three roles are active, no unexpected services.
- **No loaded models**: Unlike the AGX Orin or maynard nodes, sandbox runs no inference workloads.
- **Docker Compose**: The `enable_sandbox_services.yml` playbook launches `docker compose up -d` from `/mnt/ssd/ee-kanban`, keeping container definitions on persistent storage.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile — data vanishes on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Samba / smbd** | Software providing file-sharing services compatible with Windows SMB/CIFS protocol. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **drift** | The difference between a node's defined (intended) state and its detected (actual) state. |
| **fstab** | `/etc/fstab` — a configuration file listing filesystems to mount at boot. |
| **nofail** | A mount option meaning "don't panic if this device is missing at boot." |
| **noatime** | A mount option that skips updating file access timestamps, reducing writes. |
| **overlayroot-chroot** | A command that enters the *base* (read-only) filesystem layer, allowing persistent edits that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:08 AM EST.*
