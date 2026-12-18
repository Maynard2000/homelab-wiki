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
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; the other must be stopped or remapped.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (guest access disabled)
- **Masks:** `0664` file / `0775` directory

### Docker Workloads

The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to enable Docker and Samba inside the persistent base image, then starts them immediately. It also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped`, mapping host port 8088 to container port 80, and verifies HTTP 200 response post-deploy.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook — root becomes tmpfs overlay.
2. **Kernel** reads `/boot/firmware/cmdline.txt` including `usb-storage.quirks=174c:55aa:u`.
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (`LABEL=ee-ssd`).
4. **systemd** starts Docker, Samba, and any enabled services.

### Key Deployment Patterns

**Persisting across reboots:** Because the root is ephemeral, critical configuration (fstab entries, enabled services) must be written into the base image using `overlayroot-chroot`. This wraps commands in a chroot into the underlying read-only root, making changes permanent.

**USB quirk fix:** The `fix_sandbox_usb_quirk.yml` playbook uses a regex-replace to prepend `usb-storage.quirks=174c:55aa:u` to `cmdline.txt` (idempotent — won't duplicate if already present), then reboots with a 120-second timeout.

**SSD setup:** The `setup_sandbox_ssd.yml` playbook formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry via `overlayroot-chroot`.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node YAML's `services` block; service management is handled entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are unused. `nodiscard` disables it, common over USB where TRIM may not be supported. |
| **USB quirk** | A kernel parameter that forces specific USB device behavior (here, `u` = ignore UAS driver, use standard USB mass storage). |
| **fstab** | `/etc/fstab` — the file listing filesystems to mount at boot. |
| **Samba / smbd** | Software providing file sharing over SMB/CIFS protocol, compatible with Windows, macOS, and Linux. `smbd` is the daemon. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means perfect alignment. |
| **chroot** | Change root — temporarily altering the apparent root directory for a process, used here to write to the base image beneath the overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:29 AM EST.*
