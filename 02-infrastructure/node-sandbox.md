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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, auth share |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time; they serve different purposes (reverse proxy vs. static Kanban HTML).

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

### Docker Workloads

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container named `nginx_sandbox` with `restart_policy: unless-stopped`, mapping host port 8088 to container port 80. The `enable_sandbox_services.yml` playbook also starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot-Time Overlayroot Setup

The `sandbox-immutable.yml` playbook:

1. Installs the `overlayroot` package via apt.
2. Writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`.
3. Runs `update-initramfs -u` to activate the overlay hook at boot.

### SSD Persistence

The `setup_sandbox_ssd.yml` playbook:

1. Formats `/dev/sda1` as ext4 with label `ee-ssd` and `-E nodiscard`.
2. Creates `/mnt/ssd` and mounts it immediately.
3. Persists the fstab entry inside the read-only rootfs using `overlayroot-chroot`, ensuring the mount survives reboots.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and reboots the node (120-second timeout) to apply the kernel-level quirk.

### Enabling Services on Immutable Root

Because the root filesystem is read-only, systemd service enablement must be performed inside the overlay using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the symlinks into the persistent base image rather than the ephemeral overlay.

### systemd Unit: EE Kanban Web

The `deploy_ee_kanban_sandbox.yml` playbook creates `/etc/systemd/system/ee-kanban-web.service`:

- **User:** `maynard`
- **WorkingDirectory:** `/srv/ee-workspace/web`
- **ExecStart:** `python3 -m http.server 8088`
- **Restart:** `always`
- **WantedBy:** `multi-user.target`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM; data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel early in boot to mount the real root. |
| **ext4** | Fourth Extended filesystem, the standard Linux journaling filesystem. |
| **nodiscard** | An ext4 format option that disables TRIM/discard operations, useful over USB where TRIM is unreliable. |
| **USB quirk** | A kernel flag that forces specific USB device behavior (here, `u` = ignore UAS, use USB mass-storage driver). |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SMB / smbd** | Server Message Block protocol; `smbd` is the Samba daemon providing file shares. |
| **fstab** | `/etc/fstab` — the file listing filesystems to mount at boot. |
| **systemd** | The init system and service manager used by modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **drift** | The difference between defined (desired) state and detected (actual) state in infrastructure. |
| **overlayroot-chroot** | A command that enters the persistent base image's chroot, allowing writes that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:20 AM EST.*
