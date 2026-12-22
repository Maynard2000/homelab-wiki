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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its initial registration with the inventory.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Overlayroot Configuration

The playbook `sandbox-immutable.yml` writes `/etc/overlayroot.conf` with:

```
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After writing the config, it rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The `overlayroot-chroot` command is used in subsequent playbooks to persist changes (fstab entries, systemd enables) into the base image layer.

### SSD Setup

`setup_sandbox_ssd.yml` performs three key steps:

1. **Formats** `/dev/sda1` as ext4 with label `ee-ssd` and `-E nodiscard`
2. **Mounts** it immediately at `/mnt/ssd` with `defaults,noatime,nofail`
3. **Persists** the fstab entry inside the read-only root via `overlayroot-chroot`

### Services Deployed

- **Docker** — enabled via `overlayroot-chroot` for container workloads
- **Samba (smbd)** — authenticated share `[ee-workspace]` at `/srv/ee-workspace`, user `maynard`, writable
- **EE Kanban Web** — systemd service `ee-kanban-web.service` running `python3 -m http.server 8088` from `/srv/ee-workspace/web`
- **Nginx** — Docker container `nginx_sandbox` (image `nginx:alpine`) mapping host port `8088` → container port `80`

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |

> **Note:** Both the Kanban web server and Nginx container target port 8088. Only one can bind at a time — ensure they are not run simultaneously.

### Systemd Units

**`ee-kanban-web.service`** (deployed by `deploy_ee_kanban_sandbox.yml`):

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

### Boot & Kernel Parameters

`/boot/firmware/cmdline.txt` must contain:

```
usb-storage.quirks=174c:55aa:u
```

This is applied idempotently by `fix_sandbox_usb_quirk.yml`, which uses a negative-lookahead regex to avoid duplication, then reboots with a 120-second timeout.

### Deployment Order

1. `fix_sandbox_usb_quirk.yml` — USB quirk + reboot
2. `sandbox-immutable.yml` — overlayroot setup + reboot
3. `setup_sandbox_ssd.yml` — format & mount SSD
4. `enable_sandbox_services.yml` — Docker & Samba
5. `deploy_ee_kanban_sandbox.yml` — Samba share + Kanban web
6. `sandbox_nginx.yml` — Nginx container (alternative to Kanban web)

### Drift & Remediation

Since `detected: unreachable` and `drift: present`, the node needs to be powered on and reachable via SSH before discovery can reconcile defined vs. actual state. Once online, re-run discovery to populate `roles.detected` and `services.detected`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem; contents are lost on reboot |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root |
| **ext4** | Fourth Extended filesystem — standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which blocks are no longer in use; disabled over USB (`nodiscard`) |
| **fstab** | `/etc/fstab` — file listing filesystems to mount at boot |
| **SMB / Samba** | Server Message Block protocol / Samba implementation — file sharing between Linux and other OSes |
| **systemd** | The default init system and service manager on modern Linux distributions |
| **Ansible** | An agentless automation tool using YAML playbooks to configure remote hosts over SSH |
| **drift** | Discrepancy between defined (desired) state and detected (actual) state of a node |
| **USB quirk** | A kernel parameter forcing specific USB device behavior to work around enumeration or protocol issues |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:20 AM EST.*
