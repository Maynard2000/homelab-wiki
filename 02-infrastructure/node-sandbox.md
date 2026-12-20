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
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service Details

**Docker & Samba** are enabled inside the read-only rootfs using `overlayroot-chroot`, which lets you modify the base image's systemd configuration without booting into a disabled-overlay state. Both services are then started normally.

**Nginx** runs as a Docker container (`nginx:alpine`) named `nginx_sandbox`, mapping host port **8088** to container port 80. The user `maynard` is added to the `docker` group for socket access.

**EE Kanban** deploys two components:

- A **Samba share** (`[ee-workspace]`) at `/srv/ee-workspace`, authenticated for user `maynard` only, with group-writable masks (`0664`/`0775`).
- A **systemd web service** (`ee-kanban-web.service`) running `python3 -m http.server` on port **8088** from `/srv/ee-workspace/web`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Nginx (Docker) | 8088 | HTTP |
| EE Kanban web | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; the other must be stopped or remapped before starting the second.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service` and `smbd.service` (both enabled in the base image).

### Applying Changes

Because the root resets on every reboot, all persistent changes must be written into the base image. The standard workflow:

```bash
# 1. Disable overlay
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled

# 2. Reboot and make persistent changes
#    (use overlayroot-chroot or boot with overlay off)

# 3. Re-enable overlay
ansible-playbook sandbox-immutable.yml

# 4. Reboot — changes are now baked in
```

### SSD Setup

The `setup_sandbox_ssd.yml` playbook formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, and persists the fstab entry inside the overlay using `overlayroot-chroot`.

### USB Quirk Fix

`fix_sandbox_usb_quirk.yml` prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then triggers a reboot with a 120-second timeout.

### Service Enablement Inside Overlay

`enable_sandbox_services.yml` uses `overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'` to write enablement symlinks into the base image. It also starts `ee-kanban` via `docker compose up -d` from `/mnt/ssd/ee-kanban`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding all changes at reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem, a standard Linux journaling filesystem. |
| **nodiscard** | An ext4 format option that disables TRIM/discard operations, useful over USB where TRIM is unreliable. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (by vendor:product ID) to work around enumeration or protocol issues. |
| **SMB / Samba** | Server Message Block protocol; Samba is the open-source implementation that lets Linux share files over the network. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:28 AM EST.*
