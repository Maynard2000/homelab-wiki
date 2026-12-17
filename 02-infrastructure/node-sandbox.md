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
| `setup_sandbox_ssd.yml` | Format, mount & persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, share `ee-workspace` |
| Docker | — | Native, enabled via overlayroot-chroot |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Overlayroot-Chroot Pattern

Because the root is read-only, enabling services or editing persistent config files requires the `overlayroot-chroot` pattern. The playbook wraps commands inside `overlayroot-chroot /bin/bash -c '...'` so that changes land in the **base image** (not the ephemeral overlay). This is used for:

- Adding fstab entries (`setup_sandbox_ssd.yml`)
- Enabling systemd units like `docker.service` and `smbd.service` (`enable_sandbox_services.yml`)

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook (installed by `update-initramfs -u`).
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **Overlay** mounts tmpfs (1536 MB) over the read-only SD card root.
4. **fstab** (in base image) mounts `LABEL=ee-ssd` at `/mnt/ssd`.
5. **systemd** starts enabled services (Docker, smbd, ee-kanban-web).

### Key Deployment Details

- **Nginx container** uses `restart_policy: unless-stopped` and maps host `8088` → container `80`. The playbook verifies HTTP 200 with a retry loop (10 attempts, 2s delay).
- **EE Kanban web** runs as a systemd unit (`ee-kanban-web.service`) executing `python3 -m http.server 8088` from `/srv/ee-workspace/web`, with `Restart=always`.
- **Docker Compose** for the Kanban stack is invoked from `/mnt/ssd/ee-kanban` via `docker compose up -d`.
- **User `maynard`** is added to the `docker` group for socket access.

### Drift Status

The node reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node YAML's `services` block; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **tmpfs** | Temporary filesystem — RAM-backed storage that vanishes on reboot |
| **overlayroot** | Debian package that layers a writable overlay over a read-only root |
| **initramfs** | Initial RAM filesystem — minimal filesystem loaded by kernel at boot |
| **ext4** | Fourth Extended filesystem — standard Linux journaling filesystem |
| **TRIM** | SSD command to reclaim unused blocks; disabled over USB (`nodiscard`) |
| **USB quirk** | Kernel flag to work around device-specific enumeration bugs |
| **fstab** | `/etc/fstab` — file listing filesystems to mount at boot |
| **systemd** | Linux init system and service manager |
| **Samba / smbd** | SMB/CIFS file-sharing daemon for cross-platform network shares |
| **Docker Compose** | Tool for defining and running multi-container Docker applications |
| **drift** | Mismatch between defined (desired) state and detected (actual) state |
| **IaC** | Infrastructure as Code — managing systems via declarative config files |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:40 PM EST.*
