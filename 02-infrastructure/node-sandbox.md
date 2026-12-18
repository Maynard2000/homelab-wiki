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
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to `cmdline.txt` |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Unit / Container |
|---|---|---|
| Nginx (Docker) | 8088 | `nginx_sandbox` (nginx:alpine) |
| EE Kanban Web | 8088 | `ee-kanban-web.service` |
| Samba (smbd) | 445 | `smbd.service` |
| Docker | — | `docker.service` |

> **Note:** Both Nginx and EE Kanban Web bind to port 8088. Only one should run at a time, or ports must be reassigned.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `[ee-workspace]`
- **Path:** `/srv/ee-workspace`
- **Access:** authenticated only (`guest ok = no`), restricted to user `maynard`
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

### Docker & Container Workloads

The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to enable Docker and Samba inside the read-only rootfs — a critical pattern for immutable systems. It also starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped`, mapping host port 8088 to container port 80, and verifies HTTP 200 response post-deploy.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key Deployment Patterns

**Persisting inside an immutable rootfs:** Standard `systemctl enable` writes to the overlay, which vanishes on reboot. The `enable_sandbox_services.yml` playbook wraps enable commands inside `overlayroot-chroot`:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes directly to the base image's systemd configuration so services survive reboots.

**USB quirk application:** The `fix_sandbox_usb_quirk.yml` playbook uses a regex-replace to prepend the quirk string to `cmdline.txt` (idempotent — skips if already present), then triggers a reboot with a 120-second timeout.

**SSD setup:** The `setup_sandbox_ssd.yml` playbook formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the overlay via `overlayroot-chroot`.

### Systemd Unit: ee-kanban-web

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

This serves static Kanban HTML files via Python's built-in HTTP server, running as user `maynard` with automatic restart on failure.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot. Used here as the writable overlay layer. |
| **overlayroot** | A Debian package that layers a writable overlay (tmpfs) on top of a read-only root filesystem. All changes reset on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux filesystem for hard drives and SSDs. |
| **nodiscard** | An ext4 format option that disables TRIM/discard operations. Used here because TRIM over USB is unreliable. |
| **USB quirk** | A kernel parameter that forces specific USB device behavior (here, `u` = ignore UAS driver, fall back to standard USB storage) to fix enumeration issues. |
| **cmdline.txt** | The Raspberry Pi's kernel command-line file at `/boot/firmware/cmdline.txt`. Read once at boot; parameters here configure kernel behavior. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot, where, and with what options. |
| **overlayroot-chroot** | A command that enters a chroot environment into the *base* (read-only) filesystem, allowing writes that persist across reboots. Essential for enabling services on immutable systems. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **Samba (smbd)** | A service that provides file sharing over the SMB/CIFS protocol, allowing Linux machines to share files with Windows, macOS, and other Linux systems. |
| **Docker Compose** | A tool for

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:29 AM EST.*
