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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Services

**Docker** is enabled inside the overlay root via `overlayroot-chroot`, which lets you persist `systemctl enable` calls into the base image's systemd configuration. The `enable_sandbox_services.yml` playbook starts both `docker` and `smbd` immediately after enabling them.

**Nginx** runs as a Docker container (`nginx:alpine`) mapped to host port **8088**. The `sandbox_nginx.yml` playbook deploys it with a restart policy of `unless-stopped` and verifies HTTP 200 on the host port before completing.

**EE Kanban** is a static web server (`python3 -m http.server`) running as a systemd unit `ee-kanban-web.service` on port **8088**, serving from `/srv/ee-workspace/web`. A Samba share (`[ee-workspace]`) exposes the same workspace directory to authenticated user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Overlayroot Persistence Pattern

Because the root is read-only, any change that must survive a reboot requires writing into the base image via `overlayroot-chroot`. This pattern appears in two playbooks:

1. **`setup_sandbox_ssd.yml`** — creates `/mnt/ssd` and appends the fstab entry inside the chroot.
2. **`enable_sandbox_services.yml`** — runs `systemctl enable docker.service smbd.service` inside the chroot so those units start on every boot.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Nginx (Docker) | 8088 | HTTP |
| EE Kanban (systemd) | 8088 | HTTP |

> **Note:** Both Nginx and EE Kanban target port 8088. Only one can bind at a time; the other must be stopped or remapped before starting the second.

### Boot & Kernel Configuration

The USB quirk is injected into `/boot/firmware/cmdline.txt` by `fix_sandbox_usb_quirk.yml`, which prepends `usb-storage.quirks=174c:55aa:u` to the existing kernel command line using a regex guard to avoid duplicates. A reboot follows immediately (`reboot_timeout: 120`).

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `network.target` |
| `docker.service` | system | enabled via overlayroot-chroot |
| `smbd.service` | system | enabled via overlayroot-chroot |

The `ee-kanban-web.service` runs as user `maynard`, executes `python3 -m http.server 8088` from the workspace web directory, and restarts on failure (`Restart=always`).

### Recommended Deployment Order

1. `fix_sandbox_usb_quirk.yml` — ensures SSD is reliably detected
2. `setup_sandbox_ssd.yml` — formats and mounts persistent storage
3. `sandbox-immutable.yml` — applies overlayroot (or re-enables after patching)
4. `enable_sandbox_services.yml` — activates Docker and Samba
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploys web services

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, discarding all changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | Filesystem table (`/etc/fstab`) — lists devices and mount points to be mounted at boot. |
| **Samba / smbd** | SMB/CIFS file-sharing implementation for Linux; `smbd` is the daemon serving shares. |
| **Nginx** | High-performance HTTP server and reverse proxy, commonly run in lightweight containers. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Drift** | A mismatch between defined (desired) state and detected (actual) state in the homelab inventory. |
| **`overlayroot-chroot`** | A helper that enters the base (read-only) image's filesystem so persistent changes can be written before the next reboot. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:10 PM EST.*
