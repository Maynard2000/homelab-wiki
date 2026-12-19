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
| `setup_sandbox_ssd.yml` | Format USB SSD, mount & persist fstab |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to `cmdline.txt` |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web bind to port **8088**. Only one can be active at a time; they serve different purposes and should not run simultaneously.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`:

- **Share name:** `ee-workspace`
- **Access:** user `maynard` only (guest access disabled)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`
- **Force user:** `maynard`

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts an `ee-kanban` container via `docker compose up -d` from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with restart policy `unless-stopped`.

---

## Deployment & Wiring

### Boot-Time Overlayroot Setup

The `sandbox-immutable.yml` playbook performs three critical steps:

1. **Installs** the `overlayroot` package via apt.
2. **Writes** `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`.
3. **Rebuilds initramfs** (`update-initramfs -u`) so the overlay hook activates at boot.

The config file includes a comment documenting the update workflow: disable overlay → reboot → patch → re-enable.

### SSD Provisioning

The `setup_sandbox_ssd.yml` playbook handles the full SSD lifecycle:

1. **Formats** `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`.
2. **Creates** `/mnt/ssd` in the active overlay.
3. **Mounts** immediately via `LABEL=ee-ssd`.
4. **Persists** the fstab entry inside the read-only base image using `overlayroot-chroot`, ensuring the mount survives reboots.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots with a 120-second timeout.

### Service Persistence in Read-Only Root

Because the root filesystem is immutable, enabling services requires writing into the base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures systemd unit symlinks persist across reboots in the read-only base layer.

### EE Kanban Web Service

A dedicated systemd unit (`ee-kanban-web.service`) runs a Python HTTP server on port 8088, serving static files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always` and is enabled via `multi-user.target`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM. Data is fast but lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, so changes vanish on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that prepares the real root filesystem before the kernel mounts it. |
| **ext4** | The fourth extended filesystem for Linux — a standard, journaled filesystem for storage devices. |
| **nodiscard** | An ext4 format option that disables TRIM/discard commands, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (by vendor:product ID) to work around enumeration or protocol issues. |
| **cmdline.txt** | The Raspberry Pi boot configuration file containing kernel command-line parameters, located at `/boot/firmware/cmdline.txt`. |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points the OS should mount at boot. |
| **SMB / Samba** | Server Message Block protocol / Samba — the Linux implementation for file and print sharing over a network. |
| **systemd** | The default init system and service manager for most modern Linux distributions. |
| **Ansible** | An automation tool that configures servers using YAML-based playbooks and declarative task definitions. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means perfect alignment. |
| **overlayroot-chroot** | A command that lets you enter and modify the read-only base image beneath the overlay, used to persist changes that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:33 AM EST.*
