# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](/glossary#ci-cd) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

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
| `sandbox_nginx.yml` | Docker Nginx container |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| `ee-kanban-web` | 8088 | systemd (Python HTTP) |
| `nginx_sandbox` | 8088→80 | Docker container |
| `smbd` (Samba) | 445 | systemd |
| `docker` | — | systemd |

The **EE Kanban web server** (`ee-kanban-web.service`) runs as user `maynard`, serving static HTML from `/srv/ee-workspace/web` via `python3 -m http.server` on port **8088**. A Samba share `[ee-workspace]` exposes `/srv/ee-workspace` with authenticated access for user `maynard` only (`guest ok = no`, `force user = maynard`).

An alternative Nginx deployment (`sandbox_nginx.yml`) also targets port 8088 using a Docker container (`nginx:alpine`), mapping host port 8088 to container port 80.

### Working Inside the Immutable Root

Because the root is read-only, persistent configuration changes must be written into the base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` playbooks both use this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This chroots into the underlying read-only filesystem and applies changes that survive reboots.

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and `ee-kanban-web`.

### Key Deployment Steps

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots with a 120-second timeout.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and `-E nodiscard`, mounts it immediately, then persists the fstab entry inside the base image via `overlayroot-chroot`.

**Immutable Config** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the hook activates on next boot.

**Service Persistence** (`enable_sandbox_services.yml`): Enables Docker and Samba inside the read-only root via `overlayroot-chroot`, then starts them in the live overlay. Also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Drift & Remediation

With `drift: present` and `detected: unreachable`, the node needs to be brought online and a discovery cycle run to reconcile defined roles against observed state. Once reachable, re-running the playbook suite will re-apply all configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are unused. `nodiscard` disables it, useful over USB where TRIM may be unreliable. |
| **USB quirk** | A kernel flag that forces specific USB device behavior (here, `u` = ignore UAS driver, use standard USB storage). |
| **Samba / smbd** | Samba implements SMB/CIFS file sharing on Linux; `smbd` is the daemon that serves shares. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Ansible playbook** | A YAML file defining ordered tasks to configure remote hosts. |
| **fstab** | `/etc/fstab` — the file listing filesystems to mount at boot. |
| **drift** | The difference between defined (desired) state and detected (actual) state in the homelab inventory. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:29 AM EST.*
