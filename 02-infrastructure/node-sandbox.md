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

### Immutable Root Configuration

The `sandbox-immutable.yml` playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with the tmpfs overlay directive, and rebuilds the initramfs so the hook activates at boot. The overlay size is set to **1536 MB** via the `overlay_mode` variable, which can be overridden at runtime with `-e overlay_mode=disabled`.

### SSD Setup & Persistence

The `setup_sandbox_ssd.yml` playbook formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, and then persists the fstab entry **inside the overlay** using `overlayroot-chroot`. This two-step approach ensures the mount survives reboots even though the root filesystem is ephemeral.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex guard that prevents duplication, then triggers a reboot with a 120-second timeout to apply the kernel parameter.

### Service Enablement

Because the root is read-only, standard `systemctl enable` calls won't persist. The `enable_sandbox_services.yml` playbook works around this by running `systemctl enable docker.service smbd.service` inside an `overlayroot-chroot` shell, then starting both services in the live session. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Deployed Services

| Service | Port | Type |
|---|---|---|
| Samba (`smbd`) | 445 | Native |
| Nginx (`nginx_sandbox`) | 8088 | Docker |
| EE Kanban Web | 8088 | systemd |

The Nginx container (`nginx:alpine`) maps host port **8088** to container port **80** with an `unless-stopped` restart policy. The `sandbox_nginx.yml` playbook includes a verification step that polls `http://{{ ansible_host }}:8088` up to 10 times with a 2-second delay, confirming HTTP 200 before reporting success.

The EE Kanban web service (`ee-kanban-web.service`) runs a Python 3 HTTP server on port **8088** from `/srv/ee-workspace/web`, configured as a systemd unit with `Restart=always`. A corresponding Samba share exposes `/srv/ee-workspace` with authenticated access for user `maynard` only.

---

## Deployment & Wiring

### Port Summary

| Port | Service | Protocol |
|---|---|---|
| 8088 | Nginx / Kanban Web | HTTP |
| 445 | Samba (smbd) | SMB |

### Systemd Units

Two custom [systemd](/glossary#systemd) units are deployed:

- **`ee-kanban-web.service`** — runs `python3 -m http.server 8088` from `/srv/ee-workspace/web` as user `maynard`, with `Restart=always` and `WantedBy=multi-user.target`.
- **Docker & smbd** — enabled via `overlayroot-chroot` to persist across reboots.

### Playbook Execution Order

For a fresh sandbox build, the recommended sequence is:

1. `fix_sandbox_usb_quirk.yml` — apply USB quirk, reboot
2. `setup_sandbox_ssd.yml` — format and mount SSD
3. `sandbox-immutable.yml` — enable overlayroot, reboot
4. `enable_sandbox_services.yml` — enable Docker & Samba
5. `deploy_ee_kanban_sandbox.yml` — deploy Kanban workspace
6. `sandbox_nginx.yml` — deploy Nginx container

### Drift & Registration

The node currently shows `registered: false` and `detected: unreachable` in `profile_infra.yaml`. No services are detected as running, and the defined roles (`staging-worker`, `ci-sandbox`, `immutable-debian-sandbox`) have no matching detected roles. Drift is flagged as **present**. This suggests the node needs to be brought online and a discovery pass run to reconcile defined intent with observed state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, discarding all changes on reboot. |
| **initramfs** | Initial RAM Filesystem — a temporary root filesystem loaded into memory during early boot, used to mount the real root. |
| **ext4** | Fourth Extended Filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points to be mounted at boot

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:02 PM EST.*
