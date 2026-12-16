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
| `setup_sandbox_ssd.yml` | Format & persist USB SSD mount |
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, auth for `maynard` |
| Docker | — | Native, enabled via overlayroot |

The Nginx container (`nginx_sandbox`) maps host port `8088` to container port `80` with an `unless-stopped` restart policy. The EE Kanban static web server runs as a dedicated systemd unit (`ee-kanban-web.service`) serving from `/srv/ee-workspace/web` on port `8088`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent system changes (enabling services, fstab entries) must be written into the **base image** using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the systemd symlinks into the read-only base layer so they survive reboots. The same technique is used in `setup_sandbox_ssd.yml` to persist the SSD fstab entry.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook (installed by `update-initramfs -u`).
2. **Kernel** reads `/boot/firmware/cmdline.txt` — includes `usb-storage.quirks=174c:55aa:u`.
3. **Overlayroot** mounts tmpfs overlay (1536 MB) on top of read-only base.
4. **fstab** (persisted in base) mounts `LABEL=ee-ssd` at `/mnt/ssd`.
5. **systemd** starts enabled services (Docker, smbd, ee-kanban-web).

### Key Deployment Commands

| Action | Command |
|---|---|
| Full immutable setup | `ansible-playbook sandbox-immutable.yml` |
| Patch base OS | `-e overlay_mode=disabled`, reboot, patch, re-enable |
| Fix USB quirk | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Persist SSD | `ansible-playbook setup_sandbox_ssd.yml` |
| Enable services | `ansible-playbook enable_sandbox_services.yml` |
| Deploy Nginx | `ansible-playbook sandbox_nginx.yml` |
| Deploy Kanban | `ansible-playbook deploy_ee_kanban_sandbox.yml` |

### Drift Status

The node YAML reports **drift: none** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML's service list; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the system file listing filesystems to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | A service providing file sharing over the SMB/CIFS protocol (Windows-compatible network shares). |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker** | A platform for running applications in isolated containers with defined images and ports. |
| **drift** | The difference between defined (intended) state and detected (actual) state in infrastructure management. |
| **Ansible playbook** | A YAML file defining ordered tasks to configure remote hosts automatically. |
| **overlayroot-chroot** | A command to execute operations inside the persistent base image rather than the ephemeral overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:54 PM EST.*
