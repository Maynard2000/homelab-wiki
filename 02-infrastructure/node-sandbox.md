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

The node exposes services via Docker containers and native systemd units:

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | `8088` | Docker (`nginx:alpine`) |
| EE Kanban web | `8088` | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | standard | native |
| Docker | — | native |

> **Note:** Both Nginx and EE Kanban web target port `8088`. Only one can bind at a time; they are mutually exclusive workloads.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. File masks are set to `0664` / `0775` for group-writable collaboration.

### Docker Workloads

Docker is enabled inside the overlayroot base image via `overlayroot-chroot`, ensuring the service survives reboots. The `enable_sandbox_services.yml` playbook enables both `docker.service` and `smbd.service` persistently, then starts them immediately. A separate `docker compose up -d` command launches the EE Kanban stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service` and `smbd.service` (enabled in base image).

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and runs `update-initramfs -u` only when the config changes.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with `-L ee-ssd -E nodiscard`, mounts it immediately, then persists the fstab entry inside the overlayroot base image using `overlayroot-chroot`.

**`fix_sandbox_usb_quirk.yml`** prepends the USB quirk string to `/boot/firmware/cmdline.txt` using a regex guard to avoid duplication, then reboots with a 120-second timeout.

**`sandbox_nginx.yml`** installs `docker.io`, adds user `maynard` to the `docker` group, runs `nginx:alpine` with port mapping `8088:80`, and verifies HTTP 200 via a retry loop (10 attempts, 2-second delay).

**`deploy_ee_kanban_sandbox.yml`** configures the Samba share via `blockinfile` and creates a systemd unit (`ee-kanban-web.service`) that runs `python3 -m http.server 8088` from `/srv/ee-workspace/web` with `Restart=always`.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node profile's service list; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **DRIFT** | The difference between *defined* (intended) state and *detected* (actual) state of a node. Zero drift means perfect alignment. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **fstab** | File System Table — `/etc/fstab` tells Linux which disks to mount at boot and where. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual setup. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **tmpfs** | Temporary Filesystem — a filesystem that lives in RAM; contents are lost on reboot. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, helping maintain performance. Disabled here (`nodiscard`) because USB-connected SSDs may not support it reliably. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol bugs. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:26 PM EST.*
