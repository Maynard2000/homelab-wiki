# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its initial registration cycle.

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Key Services & Ports

| Service | Port | Type |
|---|---|---|
| `ee-kanban-web` | 8088 | systemd (Python HTTP) |
| Nginx (`nginx_sandbox`) | 8088→80 | Docker container |
| Samba (`smbd`) | 445 | systemd |
| Docker | — | systemd |

The `ee-kanban-web` service runs a static Python HTTP server from `/srv/ee-workspace/web` under user `maynard`. The Nginx container (`nginx:alpine`) also binds host port 8088 — these two are mutually exclusive and should not run simultaneously.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share `[ee-workspace]` at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Overlayroot Configuration

The file `/etc/overlayroot.conf` is managed by `sandbox-immutable.yml` with this content:

```
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After any change, `update-initramfs -u` rebuilds the initramfs to activate the hook.

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads [overlayroot](/glossary#overlayroot) hook → mounts [tmpfs](/glossary#tmpfs) overlay on read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (`LABEL=ee-ssd`).
4. **Services** start: Docker, smbd, ee-kanban-web.

### Persisting Changes Across Reboots

Because the root resets, persistent configuration must be written into the base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This pattern is used in `enable_sandbox_services.yml` to enable services and in `setup_sandbox_ssd.yml` to write the fstab entry.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots with a 120-second timeout.

### SSD Setup

`setup_sandbox_ssd.yml` formats `/dev/sda1` as ext4 with label `ee-ssd` and `-E nodiscard`, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the overlayroot chroot.

### Nginx Container Deployment

`sandbox_nginx.yml` installs Docker, adds `maynard` to the docker group, pulls `nginx:alpine`, and runs it with port mapping `8088:80`. A verification step polls `http://<host>:8088` with 10 retries at 2-second intervals.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents vanish on reboot |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem |
| **TRIM** | A command that informs SSDs which blocks are no longer in use, enabling garbage collection |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices to mount at boot |
| **systemd** | The default init system and service manager on modern Linux distributions |
| **Samba (smbd)** | An open-source implementation of SMB/CIFS networking, enabling file sharing with Windows/macOS |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols |
| **Docker** | A platform for running applications in isolated containers |
| **Nginx** | A high-performance HTTP server and reverse proxy |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines |
| **drift** | A divergence between defined (desired) state and detected (actual) state |
| **USB quirk** | A kernel flag that forces specific USB device behavior to work around hardware bugs |
| **chroot** | Change root — temporarily altering the apparent root directory for a process |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:10 AM EST.*
