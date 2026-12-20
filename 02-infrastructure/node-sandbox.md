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
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

### Docker & Container Management

Docker is enabled inside the read-only rootfs using `overlayroot-chroot` to persist the `systemctl enable` call in the base image. The Nginx container (`nginx_sandbox`) runs `nginx:alpine` with port mapping `8088:80` and restart policy `unless-stopped`. The user `maynard` is added to the `docker` group for socket access.

### EE Kanban Web Service

A dedicated systemd unit `ee-kanban-web.service` serves static Kanban HTML from `/srv/ee-workspace/web` on port 8088 via Python's built-in HTTP server. It runs as user `maynard` with `Restart=always` and is enabled at `multi-user.target`.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** — `overlayroot` hook activates tmpfs overlay on the read-only base.
2. **Kernel** — `usb-storage.quirks=174c:55aa:u` in `/boot/firmware/cmdline.txt` forces USB device to bind without the problematic UAS driver.
3. **fstab** — `LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2` mounts the SSD (persisted via `overlayroot-chroot`).
4. **systemd** — Docker, smbd, and `ee-kanban-web` start as enabled services.

### Key Deployment Commands

```bash
# Apply immutable root config
ansible-playbook sandbox-immutable.yml

# Format and mount SSD
ansible-playbook setup_sandbox_ssd.yml

# Fix USB enumeration issue
ansible-playbook fix_sandbox_usb_quirk.yml

# Enable services in base image
ansible-playbook enable_sandbox_services.yml

# Deploy Nginx container
ansible-playbook sandbox_nginx.yml

# Deploy Kanban workspace
ansible-playbook deploy_ee_kanban_sandbox.yml
```

### Persisting Changes to the Base Image

Because the root is ephemeral, any permanent change requires:

1. Run playbook with `-e overlay_mode=disabled`
2. Reboot — writes now go to the SD card directly
3. Make changes (install packages, enable services, edit fstab)
4. Re-enable overlayroot and reboot

The `overlayroot-chroot` command provides a shortcut: it opens a shell that writes to the underlying base image without a full reboot cycle. This is used in `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` to persist fstab entries and service enablement.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active`. No services are formally defined in the profile (services are managed at the playbook level rather than declared in the node YAML).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **UAS** | USB Attached SCSI — a protocol that can cause enumeration issues with certain USB-SATA bridges; the quirk forces fallback to older BOT (Bulk-Only Transport). |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally garbage-collect them; disabled over USB (`nodiscard`) because many USB bridges don't support it reliably. |
| **fstab** | `/etc/fstab` — the system file that declares which filesystems to mount at boot and where. |
| **systemd** | The init system and service manager for modern Linux; manages startup order, dependencies, and restart policies for daemons. |
| **drift** | The difference between declared intent (what you say should be true) and detected reality (what the machine actually reports). Zero drift = perfect alignment. |
| **smbd** | The Samba daemon that provides file and print sharing over the SMB/CIFS protocol (Windows file-sharing standard). |
| **Ansible playbook** | A YAML file defining a sequence of automation tasks to configure or deploy something on target hosts. |
| **overlayroot-chroot** | A command that enters the underlying base image (bypassing the overlay) so you can make persistent changes without rebooting. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:42 AM EST.*
