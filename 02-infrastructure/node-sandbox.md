# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

### Immutable Root via Overlayroot

The root filesystem runs in **tmpfs overlay mode** (`tmpfs:size=1536m`). A read-only base image sits on the SD card, and a writable RAM-backed overlay is layered on top at boot. Any writes — package installs, config edits, file creation — vanish on reboot. To update the base OS, you disable the overlay (`-e overlay_mode=disabled`), reboot, patch, then re-enable it. The `overlayroot` package installs a hook into the initramfs so the overlay is active from the earliest boot stage.

### Persistent Storage: USB SSD

Because the root is ephemeral, persistent data lives on an externally attached USB [SSD](/glossary#ssd):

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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed a discovery cycle.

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
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx reverse proxy |

### Overlayroot Configuration

The file `/etc/overlayroot.conf` is managed by `sandbox-immutable.yml`:

```
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After any change, `update-initramfs -u` rebuilds the initramfs so the overlay hook activates at boot.

### SSD Setup

`setup_sandbox_ssd.yml` performs three critical steps:

1. **Format** `/dev/sda1` as ext4 with label `ee-ssd` and `-E nodiscard`.
2. **Mount** immediately to `/mnt/ssd` with `defaults,noatime,nofail`.
3. **Persist** the fstab entry inside the read-only base image using `overlayroot-chroot`, ensuring the mount survives reboots.

### Services & Workloads

The node runs containerized and native services:

| Service | Port | Type |
|---|---|---|
| Docker | — | Container runtime |
| Samba (`smbd`) | 445 | File share |
| `ee-kanban-web` | 8088 | Python HTTP server |
| Nginx (`nginx_sandbox`) | 8088→80 | Docker container |

The **EE Kanban** deployment (`deploy_ee_kanban_sandbox.yml`) configures an authenticated Samba share at `/srv/ee-workspace` restricted to user `maynard`, and creates a systemd unit `ee-kanban-web.service` that runs `python3 -m http.server 8088` from the workspace's `web/` directory.

The **Nginx** deployment (`sandbox_nginx.yml`) runs `nginx:alpine` in Docker, mapping host port `8088` to container port `80`, with a health-check loop that polls until HTTP 200 is returned.

### Enabling Services on an Immutable Root

Because the root filesystem resets on reboot, `enable_sandbox_services.yml` uses `overlayroot-chroot` to run `systemctl enable` inside the persistent base image layer. This ensures Docker and Samba are enabled across reboots despite the ephemeral overlay.

---

## Deployment & Wiring

### Boot & Kernel Parameters

The kernel command line in `/boot/firmware/cmdline.txt` includes:

```
usb-storage.quirks=174c:55aa:u
```

This is injected by `fix_sandbox_usb_quirk.yml`, which uses an idempotent regex to prepend the quirk flag, then triggers a reboot with a 120-second timeout.

### Systemd Units

| Unit | Trigger | Action |
|---|---|---|
| `ee-kanban-web.service` | `network.target` | Python HTTP on `:8088` |
| `docker.service` | System boot | Container runtime |
| `smbd.service` | System boot | Samba file sharing |

The `ee-kanban-web` unit runs as user `maynard`, with `Restart=always` and `WantedBy=multi-user.target`.

### Network Ports

| Port | Service | Protocol |
|---|---|---|
| 8088 | Kanban web / Nginx | HTTP |
| 445 | Samba | SMB |

### Operational Notes

- **To patch the base OS**: run `sandbox-immutable.yml` with `-e overlay_mode=disabled`, reboot, make changes, then re-run with the default `tmpfs:size=1536m` value.
- **SSD data** at `/mnt/ssd` persists across reboots. Docker Compose stacks (e.g., `ee-kanban`) should be stored here.
- **Drift alert**: the current `registered: false` / `detected: unreachable` status means discovery has not confirmed the node's live state. Verify connectivity and re-run discovery to clear drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem; contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, enabling immutability. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **ext4** | Fourth Extended Filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that informs SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **SMB / Samba** | Server Message Block protocol; Samba is the open-source implementation for Linux file sharing. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **drift** | A mismatch between defined (desired) state and detected (actual) state in the homelab inventory. |
| **Ansible** | An agentless

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:40 PM EST.*
