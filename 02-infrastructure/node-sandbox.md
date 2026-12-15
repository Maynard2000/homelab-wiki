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
| Nginx (`nginx:alpine`) | `8088` | Docker container |
| EE Kanban web | `8088` | systemd (Python HTTP) |
| Samba (`smbd`) | — | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web target port `8088`. Only one can bind at a time; the other must be stopped or the port reassigned.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (guest access disabled)
- **Permissions:** `0664` file / `0775` directory masks

### Docker Workloads

The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to persistently enable Docker and Samba inside the read-only base image. It also starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container named `nginx_sandbox`, mapping host port `8088` to container port `80`, with a health-check loop that polls until HTTP 200 is returned.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service`, `smbd.service`, and `ee-kanban-web.service`.

### systemd Units

The `ee-kanban-web.service` unit runs a Python 3 HTTP server on port `8088` from `/srv/ee-workspace/web`, configured with `Restart=always` and `WantedBy=multi-user.target`.

### Key Playbook Workflows

**Immutable root setup** (`sandbox-immutable.yml`):
1. Install `overlayroot` package via apt.
2. Write `/etc/overlayroot.conf` with `tmpfs:size=1536m`.
3. Rebuild initramfs (`update-initramfs -u`) so the hook activates at boot.

**SSD provisioning** (`setup_sandbox_ssd.yml`):
1. Format `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`.
2. Mount at `/mnt/ssd` with `noatime,nofail`.
3. Persist the fstab entry inside the overlay using `overlayroot-chroot`.

**USB quirk fix** (`fix_sandbox_usb_quirk.yml`):
1. Prepend `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt`.
2. Reboot with a 120-second timeout to apply the kernel parameter.

### Drift Status

The node reports **zero drift** — all defined roles match detected state. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot. Used here as the writable overlay layer. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the base OS immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem, the standard Linux journaling filesystem. |
| **nodiscard** | An ext4 format option that disables TRIM/discard operations, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel parameter that forces specific USB device behavior (here, `u` = ignore UAS driver, fall back to standard USB storage). |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba (smbd)** | A free reimplementation of SMB/CIFS networking protocols, allowing Linux to share files with Windows and other systems. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Ansible playbook** | A YAML file containing ordered lists of tasks that Ansible executes on target hosts. |
| **overlayroot-chroot** | A command that enters the persistent base image's chroot environment, allowing edits that survive reboots despite the immutable overlay. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means perfect alignment. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:23 AM EST.*
