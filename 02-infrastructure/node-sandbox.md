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

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The config file is annotated with instructions for base-OS patching.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only root via `overlayroot-chroot`. This two-step approach (mount now, persist in base image) is necessary because the live overlay is ephemeral.

**`fix_sandbox_usb_quirk.yml`** prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots the node with a 120-second timeout.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the base image, then starts both services in the live session. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**`sandbox_nginx.yml`** ensures Docker is installed, adds user `maynard` to the `docker` group, starts Docker, and runs an `nginx:alpine` container mapped to host port **8088**. A verification task polls `http://<host>:8088` until it returns HTTP 200.

**`deploy_ee_kanban_sandbox.yml`** configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only, no guest access) and creates a systemd unit `ee-kanban-web.service` that serves static HTML from `/srv/ee-workspace/web` via Python's built-in HTTP server on port **8088**.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (Docker) | 8088 | Container |
| ee-kanban-web | 8088 | systemd |
| Samba (smbd) | 445 | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and ee-kanban-web target port 8088. Only one should run at a time, or the port mapping must be adjusted.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** — `overlayroot` hook mounts tmpfs overlay on read-only SD card base.
2. **Kernel** — `usb-storage.quirks=174c:55aa:u` ensures ASMedia SSD enumerates reliably.
3. **fstab** — `LABEL=ee-ssd` mounts at `/mnt/ssd` (persisted in base image via `overlayroot-chroot`).
4. **systemd** — Docker, smbd, and ee-kanban-web start (enabled in base image).

### Systemd Units

The `ee-kanban-web.service` unit runs as user `maynard`, executes `/usr/bin/python3 -m http.server 8088` from the workspace web directory, and is configured with `Restart=always` for resilience. It is enabled via `WantedBy=multi-user.target`.

### Ansible Execution Order

For a fresh sandbox build, run playbooks in this sequence:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `setup_sandbox_ssd.yml` — format and mount SSD
3. `sandbox-immutable.yml` — enable immutable root
4. `enable_sandbox_services.yml` — Docker, Samba, Kanban
5. `sandbox_nginx.yml` — Nginx container (if needed)
6. `deploy_ee_kanban_sandbox.yml` — Samba share + web server

### Drift Status

The node YAML reports **zero drift**: all three roles are defined and detected, status is `active` across defined/detected/future states, and no loaded models are tracked.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, common over USB where TRIM may not be supported. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (by vendor:product ID) to work around enumeration or protocol issues. |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points the OS should mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Samba provides file-sharing services (SMB/CIFS protocol) to other machines;

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:34 PM EST.*
