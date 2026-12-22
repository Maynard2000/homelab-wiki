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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its registration handshake with the inventory system.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply kernel USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Immutable Root Configuration

The `sandbox-immutable.yml` playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with the tmpfs overlay directive, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The configuration file is managed by Ansible and includes a comment documenting the patch workflow.

### SSD Setup & Persistence

The `setup_sandbox_ssd.yml` playbook formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, and then **persists the fstab entry inside the read-only base image** using `overlayroot-chroot`. This two-step approach — mount in the live overlay, then write to the base — ensures the mount survives reboots even though the root itself is ephemeral.

### Service Enablement Inside Overlay

Because the root filesystem is read-only at rest, enabling systemd services requires writing into the base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this technique to enable `docker.service` and `smbd.service` in the persistent base, then starts them in the live session.

### Deployed Services

| Service | Port | Type |
|---|---|---|
| Samba (`smbd`) | 445 | Native (base image) |
| Docker | — | Native (base image) |
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban Web | 8088 | systemd + Python HTTP |

The Nginx container (`nginx:alpine`) is deployed via `sandbox_nginx.yml` with a restart policy of `unless-stopped` and a health-check loop that polls port 8088 until it returns HTTP 200. The EE Kanban web server (`deploy_ee_kanban_sandbox.yml`) runs a Python `http.server` on port 8088 from `/srv/ee-workspace/web`, managed by a dedicated systemd unit (`ee-kanban-web.service`).

> **Note:** Both Nginx and Kanban web target port 8088. Only one can bind at a time; the other must be stopped or remapped.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the [overlayroot](/glossary#overlayroot) hook → [tmpfs](/glossary#tmpfs) overlay mounted on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted in base image) → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key Ports

| Port | Service | Protocol |
|---|---|---|
| 445 | Samba | TCP |
| 8088 | Nginx or Kanban | TCP/HTTP |

### Systemd Units

- **`ee-kanban-web.service`** — runs as user `maynard`, executes `python3 -m http.server 8088` from `/srv/ee-workspace/web`, restarts on failure.
- **`docker.service`** and **`smbd.service`** — enabled in the base image via `overlayroot-chroot`.

### Playbook Execution Order

For a fresh provisioning, the correct sequence is:

1. `fix_sandbox_usb_quirk.yml` — apply USB quirk, reboot.
2. `sandbox-immutable.yml` — install overlayroot, reboot.
3. `setup_sandbox_ssd.yml` — format and mount SSD, persist fstab.
4. `enable_sandbox_services.yml` — enable Docker and Samba in base image.
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploy web workload.

### Drift & Remediation

The current drift (`defined: active` vs. `detected: unreachable`) means the node is not responding to discovery probes. Bringing it back online requires physical or remote power-cycling, then re-running the provisioning playbooks if the SD card base image has been altered.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | Temporary File System — a filesystem that lives in RAM; contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, discarding all changes at reboot. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB-attached SSDs may not support it reliably. |
| **fstab** | File System Table — `/etc/fstab` lists filesystems to mount at boot. |
| **systemd** | The default init system and service manager

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:58 AM EST.*
