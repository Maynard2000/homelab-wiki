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
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, auth-required |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; the other must be stopped or the port reassigned.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Docker & Overlayroot Interaction

Because the root filesystem is read-only, enabling services requires writing into the **base image** via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This ensures the systemd unit symlinks persist across reboots in the underlying base image rather than the ephemeral overlay.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted in base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Steps

| Step | Command / Action |
|---|---|
| Apply USB quirk | `fix_sandbox_usb_quirk.yml` → edits `cmdline.txt`, reboots |
| Format SSD | `setup_sandbox_ssd.yml` → `ext4`, label `ee-ssd`, `nodiscard` |
| Persist fstab | `overlayroot-chroot` writes to base image `/etc/fstab` |
| Enable services | `overlayroot-chroot` enables docker & smbd in base |
| Deploy Nginx | `sandbox_nginx.yml` → Docker, `nginx:alpine`, port 8088 |
| Deploy Kanban | `deploy_ee_kanban_sandbox.yml` → Samba + Python HTTP on 8088 |

### EE Kanban Web Service

The `ee-kanban-web.service` unit runs a Python 3 HTTP server on port 8088, serving static files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always` and is enabled via systemd.

### Nginx Container

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container named `nginx_sandbox`, mapping host port 8088 to container port 80. It includes a health-check loop that polls `http://<host>:8088` until HTTP 200 is returned (10 retries, 2-second delay).

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are currently defined in the profile's service list, indicating service management is handled entirely through playbooks rather than declarative profile entries.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **DRIFT** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means perfect alignment. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **initramfs** | Initial RAM Filesystem — a temporary root filesystem loaded into memory during early boot, before the real root is mounted. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative, version-controlled code (here, Ansible). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem. Changes in the overlay are lost on reboot. |
| **Samba / smbd** | A free reimplementation of SMB/CIFS networking protocols, allowing Linux to share files with Windows and other systems. `smbd` is the daemon that handles file-sharing requests. |
| **systemd** | The init system and service manager used by most modern Linux distributions. It manages boot processes, service lifecycle, and dependencies. |
| **tmpfs** | Temporary Filesystem — a filesystem that resides in RAM (or swap). It's fast but volatile; contents are lost on reboot. |
| **TRIM** | A SATA/USB command that tells an SSD which data blocks are no longer in use, allowing internal garbage collection. Disabled here (`nodiscard`) because USB enclosures often don't support it reliably. |
| **USB quirk** | A kernel parameter that forces a specific driver behavior for a USB device (identified by vendor:product ID). Here, `174c:55aa:u

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:06 AM EST.*
