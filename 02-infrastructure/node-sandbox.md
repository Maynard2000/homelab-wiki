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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD persistently |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Working Inside the Read-Only Root

Because the root filesystem resets on reboot, services that must persist across reboots require special handling. The `overlayroot-chroot` command enters the base image's filesystem, allowing you to write to `/etc/fstab`, enable systemd units, or install packages that survive the next boot. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | systemd |
| Docker | — | systemd |

The Nginx container runs `nginx:alpine`, maps host port 8088 to container port 80, and uses `restart_policy: unless-stopped`. The EE Kanban web service serves static HTML from `/srv/ee-workspace/web` via Python's built-in HTTP server on port 8088.

### Samba Share

An authenticated Samba share exposes `/srv/ee-workspace` for user `maynard` only (guest access disabled). The share is configured via `blockinfile` in `/etc/samba/smb.conf` with `force user = maynard` and standard `0664`/`0775` masks.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key Deployment Commands

| Action | Command |
|---|---|
| Apply immutable root | `ansible-playbook sandbox-immutable.yml` |
| Patch base OS | `ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled` |
| Format SSD | `ansible-playbook setup_sandbox_ssd.yml` |
| Fix USB enumeration | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Enable services | `ansible-playbook enable_sandbox_services.yml` |
| Deploy Nginx | `ansible-playbook sandbox_nginx.yml` |
| Deploy Kanban | `ansible-playbook deploy_ee_kanban_sandbox.yml` |

### Drift Status

The node reports **zero drift** — all defined roles match detected state, and status is `active` across defined, detected, and future states. No services are formally registered in the node YAML's service list; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code |
| **tmpfs** | Temporary File System — a RAM-backed filesystem; contents are lost on reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which blocks are no longer in use; disabled over USB (`nodiscard`) to avoid compatibility issues |
| **USB quirk** | A kernel parameter that forces specific USB device behavior, here ensuring reliable enumeration of the ASMedia bridge |
| **systemd** | The init system and service manager for modern Linux distributions |
| **fstab** | Filesystem Table — `/etc/fstab` lists mounts applied at boot |
| **Samba / smbd** | SMB/CIFS file-sharing protocol and its Linux daemon, enabling Windows-compatible network shares |
| **Docker** | A platform for running applications in isolated containers |
| **Nginx** | A high-performance web server and reverse proxy |
| **drift** | The difference between defined (intended) state and detected (actual) state in infrastructure management |
| **Ansible playbook** | A YAML file defining automated configuration tasks executed against target hosts |
| **overlayroot-chroot** | A command that enters the base (read-only) filesystem inside the overlayroot setup, allowing persistent writes |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:00 AM EST.*
