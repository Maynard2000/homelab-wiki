# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

### Immutable Root via Overlayroot

The root filesystem runs in **tmpfs overlay mode** (`tmpfs:size=1536m`). A read-only base image sits on the SD card, and a writable RAM-backed overlay is layered on top at boot. Any writes — package installs, config edits, file creation — vanish on reboot. To update the base OS, you disable the overlay (`-e overlay_mode=disabled`), reboot, patch, then re-enable it. The `overlayroot` package installs a hook into the initramfs so the overlay is active from the earliest boot stage.

### Persistent Storage: USB SSD

Because the root is ephemeral, persistent data lives on an externally attached USB [SSD](#learning-corner):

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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has no active discovery agent reporting back.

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

### Key Configuration Details

**Overlayroot** (`/etc/overlayroot.conf`): The file sets `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`. After any change, `update-initramfs -u` rebuilds the initramfs so the overlay hook activates at boot.

**SSD persistence**: Because the root is read-only, fstab entries and mount directories must be written *inside* the overlay's persistent base using `overlayroot-chroot`. The `setup_sandbox_ssd.yml` playbook creates `/mnt/ssd`, adds the fstab line (`LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2`), and mounts immediately.

**Service enablement**: Docker and Samba are enabled via `overlayroot-chroot` to ensure their systemd symlinks survive into the base image. The `enable_sandbox_services.yml` playbook also starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Samba (`smbd`) | 445 | Native |
| Nginx (Docker) | 8088→80 | Container |
| EE Kanban Web | 8088 | systemd |

> **Note:** Both Nginx and EE Kanban Web target port 8088. Only one can bind at a time — they are likely mutually exclusive deployments or the Nginx container replaces the Python HTTP server.

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads [overlayroot](/glossary#overlayroot) hook → mounts [tmpfs](/glossary#tmpfs) overlay on read-only root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` → ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **[systemd](/glossary#systemd)** starts enabled services ([Docker](/glossary#docker), smbd, ee-kanban-web).

### systemd Units

The `ee-kanban-web.service` runs as user `maynard`, serving static files from `/srv/ee-workspace/web` via Python's built-in HTTP server on port 8088. It uses `Restart=always` for resilience.

The Samba share `[ee-workspace]` exposes `/srv/ee-workspace` with authenticated access for user `maynard` only (`guest ok = no`, `force user = maynard`).

### Applying Changes

Since the root is immutable, all persistent configuration changes require one of:

- Writing through `overlayroot-chroot` (for base-image changes)
- Storing data on `/mnt/ssd` (for runtime data)
- Disabling overlay, rebooting, patching, re-enabling (for OS updates)

### Drift & Remediation

Current drift (`defined: active` vs `detected: unreachable`) suggests the node needs to be powered on and reachable for discovery. Once online, re-running the playbooks will reconcile defined roles and services against detected state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem; contents are lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at reboot. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points for automatic mounting at boot. |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **Samba (smbd)** | A free reimplementation of SMB/CIFS protocols, enabling file sharing with Windows and other Unix systems. |
| **Drift** | The difference between *defined* (desired) state and *detected* (actual) state in infrastructure management. |
| **overlayroot-chroot** | A command that enters the overlay's persistent base layer, allowing writes that survive reboot. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:09 PM EST.*
