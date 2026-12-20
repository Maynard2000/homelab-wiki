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
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | `8088` | Docker container |
| EE Kanban web | `8088` | systemd / Python HTTP |
| Samba (`smbd`) | — | Native service |
| Docker | — | Native service |

> **Note:** Both Nginx and EE Kanban web target port `8088`. Only one can bind at a time; they are mutually exclusive deployments.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** User `maynard` only (no guest access)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts Docker and launches an `ee-kanban` container via `docker compose up -d` from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys a standalone `nginx:alpine` container with restart policy `unless-stopped`.

### Persisting Services Across Reboots

Because the root filesystem is immutable, services must be enabled inside the persistent base image using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the systemd symlinks into the read-only base layer so they survive reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, creating the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via the `fstab` entry (persisted by `setup_sandbox_ssd.yml`).
4. **Services** (`docker`, `smbd`, `ee-kanban-web`) start from enabled units.

### Key Systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `/etc/systemd/system/` | `deploy_ee_kanban_sandbox.yml` |
| `docker.service` | System default | `enable_sandbox_services.yml` |
| `smbd.service` | System default | `enable_sandbox_services.yml` |

The `ee-kanban-web.service` runs as user `maynard`, executes `python3 -m http.server 8088` from `/srv/ee-workspace/web`, and restarts on failure (`Restart=always`).

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning containerized workloads are managed outside the formal service registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **USB quirk** | A kernel flag that forces a specific driver behavior for a particular USB device ID, often to fix enumeration or speed issues. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the system file listing filesystems to mount at boot. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba / smbd** | A service that provides file sharing over the SMB/CIFS protocol, allowing Linux machines to share files with Windows and other systems. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected) in infrastructure state. |
| **Ansible playbook** | A YAML file containing ordered tasks that Ansible executes on target hosts to configure or deploy software. |
| **overlayroot-chroot** | A command that enters the persistent base image's filesystem namespace, allowing edits that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:13 AM EST.*
