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
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, auth share |
| Docker | — | systemd |

The Nginx container runs `nginx:alpine`, mapping host port 8088 to container port 80 with an `unless-stopped` restart policy. The EE Kanban static web server uses `python3 -m http.server 8088` from `/srv/ee-workspace/web`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and standard `0664`/`0775` masks. Guest access is disabled.

### Docker & Overlayroot Interaction

Because the root filesystem is read-only, enabling services requires a special pattern. The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to write systemd enable symlinks into the persistent base image:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures Docker and Samba survive reboots. The `setup_sandbox_ssd.yml` playbook uses the same technique to persist the `/mnt/ssd` fstab entry.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via the fstab entry (persisted in the base image).
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Steps

| Step | Playbook | Notes |
|---|---|---|
| Install overlayroot | `sandbox-immutable.yml` | Rebuilds initramfs |
| Format SSD | `setup_sandbox_ssd.yml` | ext4, `nodiscard` |
| USB quirk | `fix_sandbox_usb_quirk.yml` | Reboots to apply |
| Enable services | `enable_sandbox_services.yml` | Uses `overlayroot-chroot` |
| Kanban deploy | `deploy_ee_kanban_sandbox.yml` | Samba + web service |

### Node Status

The sandbox is **registered**, **active**, and shows **no drift** between defined and detected state. No models are loaded on this node — it serves infrastructure and staging workloads only.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at reboot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the system file listing filesystems to mount at boot. |
| **systemd** | The init system and service manager used by modern Linux distributions. |
| **Samba (smbd)** | A service providing file sharing over the SMB/CIFS protocol, commonly used for Windows-compatible network shares. |
| **Nginx** | A high-performance web server and reverse proxy, often run in lightweight containers. |
| **Docker** | A platform for running applications in isolated containers. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **`overlayroot-chroot`** | A command that enters the persistent base image's chroot, allowing writes that survive reboots despite the overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:12 AM EST.*
