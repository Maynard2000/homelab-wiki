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

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles formatting, mounting, and persisting the fstab entry. Because the root filesystem is read-only, the fstab write is performed inside the overlay via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  mkdir -p /mnt/ssd
  grep -q "LABEL=ee-ssd" /etc/fstab || \
  echo "LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2" >> /etc/fstab
'
```

Mount options are `defaults,noatime,nofail` — `noatime` reduces write amplification, and `nofail` prevents boot hangs if the SSD is absent.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook adds a kernel-level USB quirk to `/boot/firmware/cmdline.txt`:

```
usb-storage.quirks=174c:55aa:u
```

This forces the ASMedia bridge into UAS (USB Attached SCSI) mode, improving throughput and reliability. The playbook triggers a reboot to apply the change.

### Service Persistence on Read-Only Root

Since the root filesystem resets on reboot, enabling services requires writing inside the overlay. The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to run `systemctl enable` for Docker and Samba, then starts them immediately:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

---

## Deployment & Wiring

### Playbook Inventory

| Playbook | Purpose |
|----------|---------|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba persistently |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Ports & Services

| Service | Port | Type |
|---------|------|------|
| `ee-kanban-web` | 8088 | systemd (Python HTTP) |
| `nginx_sandbox` | 8088→80 | Docker container |
| `smbd` | 445 | Samba file share |
| `docker` | — | Container runtime |

### Systemd: EE Kanban Web

The `deploy_ee_kanban_sandbox.yml` playbook creates a static web service for Kanban HTML files:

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

It also configures an authenticated Samba share (`[ee-workspace]`) restricted to user `maynard` with `force user = maynard` and `create mask = 0664`.

### Docker: Nginx Sandbox

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container mapped to host port 8088. It ensures Docker is installed, adds user `maynard` to the `docker` group, and verifies the container responds with HTTP 200 via a retry loop (10 attempts, 2-second delay).

### Recommended Deployment Order

1. `fix_sandbox_usb_quirk.yml` — ensures SSD is reliably detected
2. `setup_sandbox_ssd.yml` — formats and mounts persistent storage
3. `sandbox-immutable.yml` — locks down the root filesystem
4. `enable_sandbox_services.yml` — enables Docker/Samba across reboots
5. `deploy_ee_kanban_sandbox.yml` or `sandbox_nginx.yml` — deploy workloads

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Linux mechanism that mounts a read-only root filesystem with a writable RAM-backed overlay on top. Changes vanish on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM). Fast but non-persistent. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem. |
| **UAS** | USB Attached SCSI — a protocol enabling faster, more efficient USB storage communication vs. bulk-only transport. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **fstab** | `/etc/fstab` — configuration file listing filesystems to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba (smbd)** | Software providing file/printer sharing via SMB/CIFS protocol, compatible with Windows. |
| **drift** | Discrepancy between defined (desired) state and detected (actual) state of a node. |
| **overlayroot-chroot** | A command that executes operations inside the overlayroot's writable layer, used to persist config on immutable systems. |
| **noatime** | Mount option that prevents updating file access timestamps, reducing writes. |
| **nofail** | Mount option that allows boot to continue if the device is unavailable. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:51 AM EST.*
