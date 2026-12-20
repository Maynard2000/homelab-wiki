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
| EE Kanban web | 8088 | systemd / Python HTTP |
| Samba (`smbd`) | — | systemd service |
| Docker | — | systemd service |

Port **8088** is shared between the Nginx container and the EE Kanban static web server — only one should be active at a time.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (guest access disabled)
- **Permissions:** `create mask 0664`, `directory mask 0775`

### Docker & Container Management

Because the root filesystem is read-only, enabling services requires using `overlayroot-chroot` to write into the persistent base image. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures that after a reboot, Docker and Samba are enabled in the base image and start automatically.

### EE Kanban Web Service

A dedicated systemd unit (`ee-kanban-web.service`) serves static Kanban HTML files:

- **Working directory:** `/srv/ee-workspace/web`
- **ExecStart:** `python3 -m http.server 8088`
- **Restart policy:** `always`
- **User:** `maynard`

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` for reliable SSD enumeration.
3. **systemd** reads `/etc/fstab` and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Enabled services** (Docker, smbd, ee-kanban-web) start automatically.

### Key Deployment Steps

| Step | Command / Method |
|---|---|
| Apply USB quirk | `fix_sandbox_usb_quirk.yml` → reboot |
| Format SSD | `setup_sandbox_ssd.yml` (ext4, nodiscard) |
| Persist fstab | `overlayroot-chroot` writes to base image |
| Enable services | `overlayroot-chroot` + `systemctl enable` |
| Deploy Nginx | `sandbox_nginx.yml` (Docker, port 8088) |
| Deploy Kanban | `deploy_ee_kanban_sandbox.yml` (systemd) |

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected reality. No services are formally registered in the node YAML (`services.defined: []`), meaning service state is managed entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, useful over USB where TRIM may be unreliable. |
| **USB quirk** | A kernel flag that forces specific behavior for a USB device (here, `:u` forces USB mass-storage mode). |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (the Windows file-sharing standard). `smbd` is the daemon. |
| **Docker** | A platform for running applications in isolated containers. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **drift** | The difference between what is *defined* (intended state) and what is *detected* (actual state) on a node. Zero drift = perfect match. |
| **Ansible playbook** | A YAML file containing ordered tasks that automate configuration management on remote hosts. |
| **overlayroot-chroot** | A command that enters the persistent base image's filesystem namespace, allowing writes that survive reboot. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:44 PM EST.*
