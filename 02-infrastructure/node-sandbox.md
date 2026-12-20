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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Working Inside the Immutable Root

Because the root filesystem resets on reboot, persistent system changes must be written into the **base image** using `overlayroot-chroot`. This command drops you into a shell that operates on the underlying read-only root rather than the tmpfs overlay. The `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` playbooks both use this technique:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures that service enablement and fstab entries survive across reboots.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd + Python HTTP |
| Samba (`smbd`) | 445 | System service |
| Docker | — | System service |

The Nginx container runs `nginx:alpine` with port mapping `8088:80` and a restart policy of `unless-stopped`. The EE Kanban web service uses a simple `python3 -m http.server 8088` serving from `/srv/ee-workspace/web`, managed by a dedicated systemd unit (`ee-kanban-web.service`).

### Samba Share

A Samba share named `ee-workspace` is configured for authenticated access only (user `maynard`), pointing to `/srv/ee-workspace`. The share is writable with `create mask = 0664` and `directory mask = 0775`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **Root** mounts as tmpfs overlay (1536 MB writable layer).
4. **fstab** mounts `LABEL=ee-ssd` at `/mnt/ssd` (persisted via `overlayroot-chroot`).
5. **systemd** starts enabled services (Docker, Samba, ee-kanban-web).

### Key Deployment Steps

| Step | Playbook | Notes |
|---|---|---|
| Install overlayroot | `sandbox-immutable.yml` | Rebuilds initramfs |
| Format SSD | `setup_sandbox_ssd.yml` | ext4, label `ee-ssd` |
| Persist fstab | `setup_sandbox_ssd.yml` | Via `overlayroot-chroot` |
| USB quirk | `fix_sandbox_usb_quirk.yml` | Reboots to apply |
| Enable services | `enable_sandbox_services.yml` | Docker + Samba |
| Deploy Nginx | `sandbox_nginx.yml` | Verifies HTTP 200 |
| Kanban + Samba | `deploy_ee_kanban_sandbox.yml` | systemd unit + share |

### Drift Status

The node reports **zero drift** — all defined roles match detected reality. No services are formally registered in the node YAML's service list, but Docker containers and systemd units are actively running as confirmed by playbook deployments.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — persistent flash-based storage with no moving parts. |
| **USB quirk** | A kernel parameter that forces special handling of a USB device to work around enumeration or protocol issues. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba (smbd)** | A service that provides file sharing over the SMB/CIFS protocol, compatible with Windows. |
| **Nginx** | A high-performance web server and reverse proxy, often run in lightweight containers. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |
| **drift** | The difference between declared intent (defined) and observed reality (detected) in infrastructure. |
| **`overlayroot-chroot`** | A command that enters the underlying base filesystem (bypassing the overlay), allowing persistent edits. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:32 PM EST.*
