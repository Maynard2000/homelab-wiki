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
| `setup_sandbox_ssd.yml` | Format & persist USB SSD mount |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, share `ee-workspace` |
| Docker | — | Native, compose-managed |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` only (`guest ok = no`, `force user = maynard`). The Kanban web server runs as a systemd unit (`ee-kanban-web.service`) serving static HTML from `/srv/ee-workspace/web` on port 8088.

### Overlayroot-Chroot Pattern

Because the root is read-only, services that need persistent state (Docker, Samba) must be enabled **inside the overlay's chroot**. The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'` to write unit symlinks into the persistent base image. Similarly, the SSD fstab entry is persisted via `overlayroot-chroot` so the mount survives reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook → mounts tmpfs overlay on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt` → SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd` (`noatime,nofail`).
4. **systemd** starts enabled units: `docker.service`, `smbd.service`, `ee-kanban-web.service`.

### Key Deployment Steps

| Step | Command / Method |
|---|---|
| Install overlayroot | `apt: overlayroot` + write `/etc/overlayroot.conf` |
| Rebuild initramfs | `update-initramfs -u` (only on config change) |
| Format SSD | `mkfs.ext4 -L ee-ssd -E nodiscard /dev/sda1` |
| Persist fstab | `overlayroot-chroot` → append to `/etc/fstab` |
| Enable services | `overlayroot-chroot` → `systemctl enable` |
| Deploy Nginx | Docker container, port `8088:80`, `restart: unless-stopped` |
| Deploy Kanban | systemd unit, `python3 -m http.server 8088` |

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active`. No services are formally registered in the node YAML's service list (they are managed ad-hoc via playbooks rather than declared in the profile).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding all changes at reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — persistent flash-based storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the system file that declares which filesystems to mount at boot. |
| **chroot** | Change root — temporarily altering the apparent root directory for a process, used here to write into the persistent base image. |
| **systemd** | The init system and service manager for modern Linux; manages unit files that define how services start. |
| **Samba (smbd)** | A service that implements the SMB/CIFS protocol, allowing Linux to share files with Windows and other network clients. |
| **Nginx** | A lightweight, high-performance web server and reverse proxy, commonly run in containers. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **drift** | The difference between declared (defined) configuration and observed (detected) reality on a node. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **noatime** | A mount option that prevents updating file access timestamps, reducing write overhead. |
| **nofail** | A mount option that allows boot to continue even if the device is unavailable. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:27 PM EST.*
