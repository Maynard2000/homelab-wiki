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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet been onboarded into the discovery pipeline.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Immutable Root Configuration

The `sandbox-immutable.yml` playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The config file is annotated with instructions for base-OS patching via the disable-reboot-re-enable workflow.

### SSD Setup

The `setup_sandbox_ssd.yml` playbook formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, and then persists the fstab entry **inside the overlay** using `overlayroot-chroot`. This two-step approach ensures the mount survives reboots even though the root itself is ephemeral.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex guard that avoids duplication, then reboots the node with a 120-second timeout to apply the kernel parameter.

### Services

The `enable_sandbox_services.yml` playbook enables `docker.service` and `smbd.service` inside the overlay via `overlayroot-chroot`, then starts both. It also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard`, no guest access) and deploys a systemd unit `ee-kanban-web.service` that runs a Python HTTP server on port **8088**.

The `sandbox_nginx.yml` playbook installs Docker, adds user `maynard` to the `docker` group, and runs an `nginx:alpine` container mapping host port **8088** to container port **80**, with a health-check loop verifying HTTP 200.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| ee-kanban-web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both the Kanban web server and Nginx container target port 8088. Only one can bind at a time; the other must be stopped or remapped.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`), mounting `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, and `ee-kanban-web`.

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `network.target` |
| `docker.service` | upstream | boot |
| `smbd.service` | upstream | boot |

The `ee-kanban-web.service` runs as user `maynard`, serves from `/srv/ee-workspace/web`, and uses `Restart=always` for resilience.

### Key Commands

```bash
# Disable overlay to patch base OS
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled

# Re-enable overlay after patching
ansible-playbook sandbox-immutable.yml -e overlay_mode=tmpfs:size=1536m

# Start Kanban stack from persistent SSD
cd /mnt/ssd/ee-kanban && docker compose up -d
```

### Drift & Onboarding

Since `detected: unreachable`, the node needs to be brought online and registered in the inventory before discovery can confirm roles and services. Once reachable, a discovery run should populate the `detected` arrays and clear the drift flag.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents vanish on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root. |
| **fstab** | Filesystem table (`/etc/fstab`) — lists devices and mount points for automatic mounting at boot. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **SMB / smbd** | Server Message

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:57 PM EST.*
