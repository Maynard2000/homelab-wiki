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
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` with `force user = maynard` and masks `0664`/`0775`. The Kanban web service runs as a static HTTP server from `/srv/ee-workspace/web` on port **8088**, managed by the `ee-kanban-web.service` systemd unit with `Restart=always`.

### Enabling Services on an Immutable Root

Because the root filesystem resets on reboot, enabling services requires writing into the **base image** via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures the `enabled` symlinks persist across reboots. The `enable_sandbox_services.yml` playbook also starts services immediately in the live overlay and launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting a tmpfs overlay on the read-only SD card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, forcing USB enumeration for the ASMedia bridge.
3. **fstab** (persisted in the base image) mounts `LABEL=ee-ssd` at `/mnt/ssd` with `noatime,nofail`.
4. **systemd** starts enabled units: `docker`, `smbd`, `ee-kanban-web`.

### Key Deployment Steps

- **USB quirk** (`fix_sandbox_usb_quirk.yml`): Prepends the quirk string to `/boot/firmware/cmdline.txt` using a regex guard to avoid duplication, then reboots with a 120-second timeout.
- **SSD setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with `-L ee-ssd -E nodiscard`, mounts it immediately, then persists the fstab entry inside the base image via `overlayroot-chroot`.
- **Nginx** (`sandbox_nginx.yml`): Installs `docker.io`, adds `maynard` to the `docker` group, pulls `nginx:alpine`, and maps host port **8088** → container port **80**. A verification task polls `http://<host>:8088` until HTTP 200 (10 retries, 2s delay).
- **EE Kanban** (`deploy_ee_kanban_sandbox.yml`): Configures the Samba share via `blockinfile`, creates `ee-kanban-web.service`, and triggers handler-based restarts for both `smbd` and the web unit.

### Drift Status

| Field | Value |
|---|---|
| Defined | active |
| Detected | active |
| Drift | none |

The node is fully aligned with its declared intent — no configuration drift detected.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **DRIFT** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means perfect alignment. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **fstab** | File System Table — `/etc/fstab` lists devices to mount at boot. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **IaC** | Infrastructure as Code — managing servers through declarative code (here, Ansible playbooks). |
| **Nginx** | A high-performance web server / reverse proxy, often run in lightweight containers. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, resetting changes on reboot. |
| **SMB / Samba** | Server Message Block protocol; Samba is the Linux implementation for file sharing over networks. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem whose contents are lost on reboot. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use; disabled over USB (`nodiscard`) to avoid compatibility issues. |
| **USB quirk** | A kernel parameter that forces specific USB device behavior (here, reliable enumeration of an ASMedia bridge). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:56 PM EST.*
