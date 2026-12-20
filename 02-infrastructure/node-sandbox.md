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
| EE Kanban web | 8088 | systemd + Python |
| Samba (`smbd`) | — | Native service |
| Docker | — | Native service |

The Nginx container (`nginx:alpine`) maps host port 8088 to container port 80 with an `unless-stopped` restart policy. The EE Kanban static web server runs as a systemd unit (`ee-kanban-web.service`) using `python3 -m http.server 8088` from `/srv/ee-workspace/web`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. File permissions are set to `0664` (files) and `0775` (directories).

### Immutable-Root Service Persistence

Because the root filesystem resets on reboot, enabling services requires writing into the **base image** via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures systemd unit symlinks persist across reboots in the read-only base layer.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook, creating the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via the fstab entry (persisted in base image).
4. **Services** start: Docker, Samba, and `ee-kanban-web`.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format ext4, mount, persist fstab in base |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd via chroot, start them |
| 5 | `sandbox_nginx.yml` | Pull & run Nginx container on port 8088 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba, deploy Kanban web unit |

### Drift Status

The node reports **zero drift** — defined state matches detected state perfectly. No services are formally registered in the node YAML's `services` block (it's empty), meaning service management is handled entirely through playbooks rather than declarative service definitions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel to prepare the real root |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **ext4** | Fourth Extended filesystem — standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which blocks are no longer in use; unreliable over USB |
| **systemd** | The default init system and service manager on modern Linux distributions |
| **Samba (smbd)** | Software providing file/printer sharing using SMB/CIFS protocol (Windows-compatible) |
| **Nginx** | High-performance HTTP server and reverse proxy, commonly run in containers |
| **fstab** | `/etc/fstab` — file listing filesystems to mount at boot |
| **drift** | Discrepancy between defined (desired) state and detected (actual) state |
| **chroot** | Change root — temporarily alter the apparent root directory for a process |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled code |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:59 PM EST.*
