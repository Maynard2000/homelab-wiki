# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

### Immutable Root via Overlayroot

The root filesystem runs in **tmpfs overlay mode** (`tmpfs:size=1536m`). A read-only base image sits on the SD card, and a writable RAM-backed overlay is layered on top at boot. Any writes — package installs, config edits, file creation — vanish on reboot. To update the base OS, you disable the overlay (`-e overlay_mode=disabled`), reboot, patch, then re-enable it. The `overlayroot` package installs a hook into the initramfs so the overlay is active from the earliest boot stage.

### Persistent Storage: USB SSD

Because the root is ephemeral, persistent data lives on an externally attached USB [SSD](/glossary#ssd):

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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed a discovery cycle.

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
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx reverse proxy |

### Key Services & Ports

| Service | Port | Unit / Method |
|---|---|---|
| EE Kanban Web | `8088` | `ee-kanban-web.service` (systemd) |
| Nginx (Docker) | `8088` | `nginx_sandbox` container |
| Samba (`smbd`) | standard | `smbd.service` |
| Docker | — | `docker.service` |

> **Note:** Both the Kanban web server and the Nginx container target port `8088`. They are not expected to run simultaneously — the Nginx container supersedes the Python `http.server` approach.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`:

- **Share name:** `ee-workspace`
- **Valid user:** `maynard` (forced)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`
- **Guest access:** disabled

### Docker Workloads

The `enable_sandbox_services.yml` playbook enables Docker inside the read-only rootfs using `overlayroot-chroot`, then starts an `ee-kanban` compose stack from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped` and verifies HTTP 200 on port `8088`.

---

## Deployment & Wiring

### Boot-Time Overlay Configuration

The `sandbox-immutable.yml` playbook writes `/etc/overlayroot.conf`:

```ini
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

It then runs `update-initramfs -u` so the overlay hook is baked into the initramfs. Every subsequent boot starts from a clean base image.

### Persisting Changes Across Reboots

Because the root is ephemeral, any service enablement or fstab entry must be written into the **base image** via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This pattern is used in `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` to ensure Docker, Samba, and the SSD mount survive reboots.

### SSD Setup Sequence

1. **Format** `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`.
2. **Mount** to `/mnt/ssd` with `defaults,noatime,nofail`.
3. **Persist** the fstab entry inside the base image via `overlayroot-chroot`.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and triggers a reboot (120 s timeout). This forces the kernel to use `usb-storage` driver mode for the ASMedia bridge, resolving enumeration failures.

### systemd Unit: ee-kanban-web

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

The unit is deployed by `deploy_ee_kanban_sandbox.yml` and managed via a handler that reloads systemd and restarts the service.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents exist only until reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | Filesystem table (`/etc/fstab`) — lists devices and mount points to be mounted at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software providing file-sharing services (SMB/CIFS protocol) to other machines on the network. |
| **Docker** | A platform for running applications in isolated containers. |
| **Nginx** | A high-performance web server and reverse proxy. |
| **Drift** | The difference between defined (desired) state and detected (actual) state in infrastructure management. |
| **Ansible playbook** | A YAML file defining a set of tasks to automate configuration on target hosts. |
| **overlayroot-chroot

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:49 PM EST.*
