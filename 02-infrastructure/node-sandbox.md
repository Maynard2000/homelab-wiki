# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its initial registration with the discovery pipeline.

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerised Nginx on port 8088 |

### Key Services

**Samba (smbd):** An authenticated share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. File permissions are set to `0664` / `0775` masks.

**EE Kanban Web Server:** A systemd unit (`ee-kanban-web.service`) runs a Python 3 HTTP server on **port 8088**, serving static HTML from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Nginx (Docker):** A containerised `nginx:alpine` instance (`nginx_sandbox`) maps host port **8088** to container port **80**. The playbook includes a health-check loop verifying HTTP 200 before reporting success.

> **Note:** Both the Kanban web server and Nginx target port 8088. Only one can bind at a time — they are alternatives, not co-deployed.

### Overlayroot-Aware Service Management

Because the root filesystem is read-only, standard `systemctl enable` calls fail. The `enable_sandbox_services.yml` playbook works around this by using `overlayroot-chroot` to write systemd symlinks into the persistent base image:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures services survive reboots even though the overlay itself is ephemeral.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban web | 8088 | HTTP |
| Nginx (Docker) | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

### Boot & Persistence Flow

1. **Kernel boots** with `usb-storage.quirks=174c:55aa:u` from `/boot/firmware/cmdline.txt`.
2. **Initramfs** activates the [overlayroot](/glossary#overlayroot) hook, mounting a [tmpfs](/glossary#tmpfs) overlay (1536 MB) over the read-only SD card root.
3. **fstab** (persisted via `overlayroot-chroot`) mounts `LABEL=ee-ssd` at `/mnt/ssd` with `noatime,nofail`.
4. **systemd** starts enabled services ([Docker](/glossary#docker), smbd) from the base image.

### Deployment Order

When provisioning from scratch, run playbooks in sequence:

1. `fix_sandbox_usb_quirk.yml` — ensures USB SSD is detected (reboots).
2. `sandbox-immutable.yml` — installs overlayroot, rebuilds initramfs (reboots).
3. `setup_sandbox_ssd.yml` — formats and mounts the SSD, persists fstab.
4. `enable_sandbox_services.yml` — enables Docker and Samba in the base image.
5. `deploy_ee_kanban_sandbox.yml` or `sandbox_nginx.yml` — deploys the web layer.

### Drift & Remediation

Current drift (`defined: active`, `detected: unreachable`) means the discovery agent cannot reach the node. Remediation requires confirming network connectivity, SSH access, and that the discovery pipeline includes `sandbox` in its inventory scan.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that informs SSDs which blocks are no longer in use, enabling internal garbage collection. |
| **SMB / smbd** | Server Message Block — a file-sharing protocol; `smbd` is the Samba daemon implementing it. |
| **fstab** | Filesystem table — `/etc/fstab` declares which devices mount where at boot. |
| **drift** | The divergence between defined (desired) state and detected (actual) state in the homelab inventory. |
| **nofail** | A mount option meaning "don't panic if this device is missing at boot." |
| **noatime** | A mount option disabling access-time updates, reducing write overhead. |
| **systemd unit** | A declarative service definition file (`.service`) managed by systemd. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:46 AM EST.*
