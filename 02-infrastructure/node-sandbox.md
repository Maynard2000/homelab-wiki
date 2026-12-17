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
| Nginx (`nginx_sandbox`) | 8088→80 | Container |
| EE Kanban Web | 8088 | systemd |

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`.

### Docker Workloads

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container named `nginx_sandbox` on host port **8088**, with a health-check loop that retries up to 10 times. The `enable_sandbox_services.yml` playbook also starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Systemd: EE Kanban Web

A static web service (`ee-kanban-web.service`) serves Kanban HTML files from `/srv/ee-workspace/web` on port **8088** using Python's built-in `http.server` module, running as user `maynard` with `Restart=always`.

---

## Deployment & Wiring

### Boot-Time Overlayroot Setup

The `sandbox-immutable.yml` playbook performs three steps:

1. **Install** the `overlayroot` package via apt.
2. **Write** `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`.
3. **Rebuild initramfs** (`update-initramfs -u`) so the overlay hook activates at boot.

### SSD Provisioning

The `setup_sandbox_ssd.yml` playbook:

1. Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`.
2. Creates `/mnt/ssd` and mounts it immediately.
3. **Persists** the fstab entry inside the read-only base image using `overlayroot-chroot`, ensuring the mount survives reboots.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` (using a negative-lookahead regex to avoid duplicates), then reboots with a 120-second timeout.

### Enabling Services on Immutable Root

Because the root filesystem is read-only, `enable_sandbox_services.yml` uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent base image. Services are then started immediately via standard `ansible.builtin.service`.

### Node Status

| Field | Value |
|---|---|
| Registered | Yes |
| Drift | None |
| Loaded models | None |
| OS | Debian (Raspberry Pi) |
| Docker | Available |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, discarding changes at reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem, the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM tells an SSD which blocks are no longer in use. `nodiscard` disables this, useful over USB where TRIM may be unreliable. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or protocol issues. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **Samba (smbd)** | A free reimplementation of SMB/CIFS networking protocols, allowing Linux machines to share files with Windows and other systems. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means everything matches intent. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:14 PM EST.*
