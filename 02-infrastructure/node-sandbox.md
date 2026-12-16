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
| EE Kanban web | 8088 | systemd + Python |
| Samba (`smbd`) | — | Native service |
| Docker | — | Native service |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; they are mutually exclusive workloads.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

### Docker & Service Persistence

Because the root filesystem is read-only, enabling services requires writing into the **base image** via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this technique to persist `systemctl enable` for both `docker.service` and `smbd.service` inside the underlying rootfs, then starts them in the live overlay.

---

## Deployment & Wiring

### Boot-Time Flow

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **fstab** (persisted via `overlayroot-chroot`) mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services (Docker, smbd).

### Key Deployment Commands

| Action | Command |
|---|---|
| Patch base OS | `ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled` |
| Re-enable overlay | `ansible-playbook sandbox-immutable.yml` |
| Fix USB quirk | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Mount SSD | `ansible-playbook setup_sandbox_ssd.yml` |
| Enable services | `ansible-playbook enable_sandbox_services.yml` |

### systemd Unit: EE Kanban Web

The `ee-kanban-web.service` runs a Python HTTP server on port 8088 from `/srv/ee-workspace/web`, with `Restart=always` and `WantedBy=multi-user.target`. It is deployed via `ansible.builtin.copy` and activated through a handler that performs `daemon_reload`.

### Nginx Container Deployment

The `sandbox_nginx.yml` playbook installs `docker.io`, adds user `maynard` to the `docker` group, pulls `nginx:alpine`, and runs it with port mapping `8088:80` and `restart_policy: unless-stopped`. A post-deploy verification step polls `http://{{ ansible_host }}:8088` until HTTP 200 is returned (10 retries, 2s delay).

### overlayroot-chroot Pattern

A recurring pattern across playbooks: to persist changes to the base image (fstab entries, systemd enables), tasks shell into `overlayroot-chroot /bin/bash -c '...'`. This writes to the read-only SD card layer beneath the overlay, surviving reboots.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem; contents are lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use; `nodiscard` disables it over USB. |
| **USB quirk** | A kernel flag that works around hardware-specific enumeration or protocol issues with USB devices. |
| **fstab** | Filesystem table (`/etc/fstab`) — lists mounts applied at boot by systemd. |
| **systemd** | The init system and service manager for modern Linux; manages unit files for services. |
| **smbd** | Samba daemon — provides file/printer sharing via the SMB/CIFS protocol. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote hosts over SSH. |
| **drift** | The difference between defined (desired) state and detected (actual) state on a node. |
| **daemon_reload** | A systemd command (`systemctl daemon-reload`) that re-reads unit files after changes. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:29 AM EST.*
