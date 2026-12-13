# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI sandbox environment. Its defining architectural characteristic is an **immutable root filesystem** — all changes to the base OS are ephemeral and reset on reboot. This makes it ideal for testing Ansible playbooks, validating container deployments, and experimenting with services without risking permanent configuration drift.

The node runs **overlayroot** in tmpfs mode (`tmpfs:size=1536m`), meaning the root filesystem is a RAM-backed overlay on top of a read-only base image. Persistent data lives on an externally attached USB SSD mounted at `/mnt/ssd`. This separation of ephemeral OS state from persistent storage is the core design principle.

### Roles

| Role | Description |
|------|-------------|
| `staging-worker` | Pre-production testing target |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable OS environment |

The node is registered, active, and shows **zero drift** between defined and detected state. No LLM models are loaded — this is not an inference node.

---

## Configuration & Components

### Immutable Root Filesystem

The `sandbox-immutable.yml` playbook installs the `overlayroot` package and writes `/etc/overlayroot.conf`:

```ini
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After configuration, `update-initramfs -u` rebuilds the initramfs so the overlayroot hook activates at boot. To update the base OS, you must temporarily disable the overlay (`-e overlay_mode=disabled`), reboot, apply patches, then re-enable.

### USB SSD Storage

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles:

- Formatting with `nodiscard` (no TRIM on USB)
- Mounting with `defaults,noatime,nofail`
- Persisting the fstab entry inside the read-only rootfs via `overlayroot-chroot`

A companion playbook `fix_sandbox_usb_quirk.yml` adds a kernel USB quirk (`usb-storage.quirks=174c:55aa:u`) to `/boot/firmware/cmdline.txt` to resolve a device-specific enumeration issue, followed by an automatic reboot.

### Services Enabled Inside Overlay

Because the rootfs is read-only, services must be enabled inside the overlay using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

The `enable_sandbox_services.yml` playbook enables **Docker** and **Samba (smbd)**, then starts both immediately.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

| Setting | Value |
|---------|-------|
| Share name | `[ee-workspace]` |
| Path | `/srv/ee-workspace` |
| Auth | `maynard` only (no guest) |
| Permissions | `0664` files, `0775` dirs |

### Web Server (Port 8088)

Two approaches are deployed for serving content on port **8088**:

1. **Docker Nginx** (`sandbox_nginx.yml`): Runs `nginx:alpine` container mapped `8088:80` with `unless-stopped` restart policy. Includes a verification step that polls until HTTP 200.

2. **Systemd static server** (`deploy_ee_kanban_sandbox.yml`): A lightweight `python3 -m http.server 8088` running as user `maynard` from `/srv/ee-workspace/web`, managed by `ee-kanban-web.service`.

### Docker Compose

The `enable_sandbox_services.yml` playbook also launches a Docker Compose stack from `/mnt/ssd/ee-kanban` with `docker compose up -d`.

---

## Deployment & Wiring

### Playbook Execution Order

| # | Playbook | Purpose |
|---|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | Kernel USB fix + reboot |
| 2 | `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| 3 | `sandbox-immutable.yml` | Enable overlayroot |
| 4 | `enable_sandbox_services.yml` | Enable Docker & Samba |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba share + web service |
| 6 | `sandbox_nginx.yml` | Docker Nginx container |

### Ports

| Port | Service | Protocol |
|------|---------|----------|
| 8088 | Nginx / Kanban web | HTTP |
| 445 | Samba (smbd) | SMB |

### Systemd Units

| Unit | Type | Trigger |
|------|------|---------|
| `ee-kanban-web.service` | `python3 -m http.server` | `network.target` |
| `docker.service` | Docker daemon | Enabled via overlayroot-chroot |
| `smbd.service` | Samba daemon | Enabled via overlayroot-chroot |

### Key Operational Notes

- All playbooks target `hosts: sandbox` with `become: true`
- The `overlayroot-chroot` pattern is essential for any persistent system change
- The USB SSD at `/mnt/ssd` survives reboots; everything else does not
- Docker containers use `restart_policy: unless-stopped` for resilience
- The node uses `systemd` as init and has Docker available

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **CI** | Continuous Integration — automated testing/build pipeline |
| **SMB** | Server Message Block — network file-sharing protocol used by Samba |
| **Samba** | Free software implementation of SMB/CIFS file sharing for Linux |
| **tmpfs** | Temporary file system — RAM-backed storage that clears on reboot |
| **overlayroot** | Linux mechanism that mounts a read-only rootfs with a writable overlay layer |
| **initramfs** | Initial RAM filesystem — loaded by kernel at boot to prepare the real rootfs |
| **ext4** | Fourth Extended filesystem — standard Linux journaling filesystem |
| **TRIM / nodiscard** | TRIM tells SSDs which blocks are unused; `nodiscard` disables this (common for USB) |
| **fstab** | `/etc/fstab` — file listing filesystems to mount at boot |
| **noatime** | Mount option: don't update file access timestamps (reduces writes) |
| **nofail** | Mount option: don't panic if device is missing at boot |
| **systemd** | Init system and service manager for modern Linux |
| **Docker Compose** | Tool for defining and running multi-container Docker applications |
| **Drift** | Difference between declared (defined) state and actual (detected) state |
| **Kernel quirk** | A workaround flag to fix hardware-specific bugs in kernel drivers |
| **overlayroot-chroot** | Command to enter the persistent base layer for modifications that survive reboots |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:35 PM EST.*
