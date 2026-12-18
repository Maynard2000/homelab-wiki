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
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlay |

> **Note:** Port 8088 is shared between the Nginx container and the Kanban static web server. Only one can bind at a time; the active workload depends on which playbook was run last.

### Samba Share

The `ee-workspace` share is configured in `/etc/samba/smb.conf` via `blockinfile`:

- **Path:** `/srv/ee-workspace`
- **Access:** authenticated only (`guest ok = no`), user `maynard`
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

### Docker Workloads

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container named `nginx_sandbox` with `restart_policy: unless-stopped`, mapping host port 8088 to container port 80. A separate `enable_sandbox_services.yml` playbook starts an `ee-kanban` compose stack from `/mnt/ssd/ee-kanban`.

### Overlay-Aware Service Management

Because the root filesystem is read-only, enabling services requires writing into the **base image** via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This ensures the `enabled` symlinks persist across reboots even though the live overlay is ephemeral.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads `overlayroot` hook → mounts tmpfs overlay on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (from base image) → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web` | `/etc/systemd/system/ee-kanban-web.service` | `deploy_ee_kanban_sandbox.yml` |
| `docker` | system default | `enable_sandbox_services.yml` |
| `smbd` | system default | `enable_sandbox_services.yml` |

The `ee-kanban-web` unit runs `python3 -m http.server 8088` from `/srv/ee-workspace/web` under user `maynard` with `Restart=always`.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected roles, and status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning service state is managed entirely through playbooks rather than declarative inventory.

### Operational Notes

- **Reboot = reset.** Any manual change is lost. Use playbooks for all configuration.
- **Base OS updates** require: `ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled` → reboot → patch → re-enable overlay.
- **SSD data** at `/mnt/ssd` survives reboots and is the correct location for persistent workloads (Docker volumes, compose files, web content).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | Filesystem table (`/etc/fstab`) — lists devices and mount points to be mounted at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software providing file-sharing services (SMB/CIFS protocol) compatible with Windows clients. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected) in infrastructure state. |
| **Ansible playbook** | A YAML file defining ordered tasks to configure remote hosts. |
| **blockinfile** | An Ansible module that inserts or manages a block of text in a file between markers. |
| **nofail** | A mount option that prevents boot failure if the device is unavailable. |
| **noatime** | A mount option that skips updating file access timestamps, reducing writes

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:00 AM EST.*
