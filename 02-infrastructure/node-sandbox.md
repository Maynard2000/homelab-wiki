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
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time; they serve different purposes (reverse proxy vs. static Kanban HTML).

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts a Docker Compose stack from `/mnt/ssd/ee-kanban` via `docker compose up -d`. The `sandbox_nginx.yml` playbook deploys a standalone `nginx:alpine` container with restart policy `unless-stopped`.

---

## Deployment & Wiring

### Boot-Time Overlayroot Setup

The `sandbox-immutable.yml` playbook performs three steps:

1. **Install** the `overlayroot` package via apt.
2. **Write** `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`.
3. **Rebuild initramfs** (`update-initramfs -u`) so the overlay hook activates at boot.

### SSD Provisioning

The `setup_sandbox_ssd.yml` playbook:

1. Formats `/dev/sda1` as ext4 with label `ee-ssd` and `-E nodiscard`.
2. Creates `/mnt/ssd` and mounts it immediately.
3. **Persists** the fstab entry inside the read-only rootfs using `overlayroot-chroot`, which writes into the base image layer so the mount survives reboots.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots with a 120-second timeout.

### Service Persistence on Immutable Root

Because the root filesystem resets on reboot, enabling services requires writing into the base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures systemd unit symlinks persist across reboots. The `enable_sandbox_services.yml` playbook then starts both services immediately.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable by default. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem, the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which data blocks are no longer in use so it can internally erase them. `nodiscard` disables this, often used over USB where TRIM isn't reliably supported. |
| **USB quirk** | A kernel-level workaround for hardware that doesn't enumerate or behave correctly with default USB drivers. The `:u` flag tells the kernel to use the `usb-storage` driver instead of UAS. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **Samba (smbd)** | A free reimplementation of Microsoft's SMB/CIFS networking protocol, allowing Linux machines to share files with Windows, macOS, and other Linux systems. |
| **fstab** | `/etc/fstab` — the Linux file that declares which disk partitions should be mounted where at boot. |
| **overlayroot-chroot** | A command that lets you enter and modify the *base* (read-only) filesystem layer from within an active overlay session, so changes persist across reboots. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means the system matches its declared intent. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages startup, services, and system state. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:36 PM EST.*
