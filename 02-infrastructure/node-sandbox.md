# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; the other must be stopped or the port changed before deploying the second.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Valid user:** `maynard` (forced)
- **Permissions:** `0664` file / `0775` directory masks

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts Docker and launches an `ee-kanban` compose stack from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys a standalone `nginx:alpine` container with `restart_policy: unless-stopped`.

### Working Inside the Immutable Root

Because the root is read-only, persistent configuration changes (fstab entries, systemd enables) must be written into the **base image** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This chroots into the underlying SD card filesystem, bypassing the [tmpfs](/glossary#tmpfs) overlay so changes survive reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook → mounts tmpfs overlay on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted in base image) → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key Deployment Commands

| Action | Command |
|---|---|
| Apply immutable root | `ansible-playbook sandbox-immutable.yml` |
| Disable overlay for patching | `ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled` |
| Format & mount SSD | `ansible-playbook setup_sandbox_ssd.yml` |
| Fix USB enumeration | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Enable services persistently | `ansible-playbook enable_sandbox_services.yml` |
| Deploy Nginx container | `ansible-playbook sandbox_nginx.yml` |
| Deploy Kanban + Samba | `ansible-playbook deploy_ee_kanban_sandbox.yml` |

### systemd Units

The `ee-kanban-web.service` unit runs a Python HTTP server:

```ini
[Unit]
Description=EE Kanban Static Web Server
After=network.target

[Service]
User=maynard
WorkingDirectory=/srv/ee-workspace/web
ExecStart=/usr/bin/python3 -m http.server 8088
Restart=always

[Install]
WantedBy=multi-user.target
```

### Drift Remediation

With `drift: present` and `detected: unreachable`, the node needs to be brought online and a discovery run executed to populate the `detected` roles and services fields. Once reachable, re-running the playbooks will reconcile defined intent with observed state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code changes. |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol issues. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba (smbd)** | An open-source implementation of SMB/CIFS networking, enabling file sharing with Windows and other clients. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML manifest. |
| **Drift** | The difference between defined (desired) state and detected (actual) state in infrastructure management. |
| **Ansible playbook** | A YAML file defining ordered tasks to configure remote hosts over SSH. |
| **fstab** | `/etc/fstab` — the Linux file listing filesystems to mount at boot. |
| **nofail** | A mount option that prevents boot failure if the

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:49 PM EST.*
