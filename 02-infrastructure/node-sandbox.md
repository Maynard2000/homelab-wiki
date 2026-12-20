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
| `setup_sandbox_ssd.yml` | Format and mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd + Python |
| Samba (`smbd`) | — | Native service |
| Docker | — | Native service |

The Nginx container (`nginx_sandbox`) maps host port 8088 to container port 80 with an `unless-stopped` restart policy. The EE Kanban static web server runs via `python3 -m http.server 8088` from `/srv/ee-workspace/web`, managed by a dedicated `ee-kanban-web.service` systemd unit.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Immutable Rootfs Workaround

Because the root filesystem resets on reboot, services that must persist across reboots are enabled inside the **base image** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the systemd symlinks into the read-only base layer so they survive the next reboot. The same technique is used to persist the `/etc/fstab` entry for the USB SSD mount.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** mounts `/mnt/ssd` via `LABEL=ee-ssd` (fstab entry persisted in base image).
4. **Services** start: Docker, Samba, and `ee-kanban-web` are enabled at `multi-user.target`.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format ext4, mount, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd in base, start services |
| 5 | `sandbox_nginx.yml` | Pull `nginx:alpine`, run on port 8088 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba, deploy Kanban web service |

### Drift Status

The node reports **zero drift** — all defined roles match detected reality. No services are formally registered in the node YAML (`services.defined: []`), meaning service-level monitoring is handled at the playbook level rather than through the profile infrastructure registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **SSD** | Solid-State Drive — persistent flash-based storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — a system file listing filesystems to mount at boot. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba (smbd)** | A service that provides file sharing over the SMB/CIFS protocol, commonly used for Windows-compatible network shares. |
| **Nginx** | A high-performance web server and reverse proxy, often used to serve static content or proxy applications. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and dependencies. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **kernel quirk** | A workaround flag that forces the kernel to handle a specific hardware device differently to avoid bugs. |
| **chroot** | Change root — temporarily changing the apparent root directory, here used to write into the base image layer. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:10 PM EST.*
