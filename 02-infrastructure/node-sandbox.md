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
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd / Python HTTP |
| Samba (`smbd`) | 445 | Native (via overlayroot-chroot) |
| Docker | — | Native (via overlayroot-chroot) |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time; they serve overlapping workspace roles.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. The share is browseable, writable, and uses `0664`/`0775` masks.

### Docker Workloads

The `sandbox_nginx.yml` playbook runs an `nginx:alpine` container named `nginx_sandbox` with `restart_policy: unless-stopped`, mapping host port 8088 to container port 80. The `enable_sandbox_services.yml` playbook also starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot-Time Overlayroot Setup

The `sandbox-immutable.yml` playbook performs three steps:

1. **Install** the `overlayroot` package via apt.
2. **Write** `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`.
3. **Rebuild initramfs** (`update-initramfs -u`) so the overlay hook activates at boot.

The config file includes a comment documenting the update workflow: disable overlay → reboot → patch → re-enable.

### SSD Provisioning

The `setup_sandbox_ssd.yml` playbook:

1. Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`.
2. Creates `/mnt/ssd` and mounts it immediately.
3. **Persists** the fstab entry inside the read-only base image using `overlayroot-chroot`, ensuring the mount survives reboots.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots with a 120-second timeout.

### Service Persistence Inside Overlayroot

Because the root filesystem is immutable, enabling services requires writing into the base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook runs:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This ensures Docker and Samba are enabled across reboots despite the ephemeral root.

### EE Kanban Web Service

A dedicated systemd unit (`ee-kanban-web.service`) is deployed to serve static Kanban HTML from `/srv/ee-workspace/web` on port 8088 using Python's built-in HTTP server. It runs as user `maynard` with `Restart=always` and is enabled via `multi-user.target`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **tmpfs** | Temporary File System — a RAM-backed filesystem; contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB-attached SSDs may not support it reliably. |
| **USB quirk** | A kernel-level workaround for hardware-specific bugs or enumeration issues with USB devices. |
| **fstab** | Filesystem Table (`/etc/fstab`) — a configuration file listing disk partitions and mount points to be mounted at boot. |
| **Samba / smbd** | An open-source implementation of SMB/CIFS networking protocols, allowing Linux machines to share files with Windows and other systems. `smbd` is the daemon that handles file sharing. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages system startup, services, and targets. |
| **Ansible playbook** | A YAML file defining a set of tasks to automate configuration management across remote hosts. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML manifest. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node. Zero drift means the system matches its declared configuration. |
| **`overlayroot-chroot`** | A command that lets you enter the persistent base image's filesystem from within the running overlay environment, allowing you to make changes that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:49 PM EST.*
