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
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx reverse proxy |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): The playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs via `update-initramfs -u` so the hook activates at boot. The overlay mode is parameterized — passing `-e overlay_mode=disabled` temporarily gives full read-write access for maintenance.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. The mount is applied immediately and then persisted into the base image's `/etc/fstab` using `overlayroot-chroot`, which writes into the underlying read-only layer so the mount survives reboots.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and triggers a reboot. The `u` flag forces USB-attached [SCSI](#learning-corner) command mode, bypassing a known enumeration issue with the ASMedia bridge.

**Service Persistence** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` alone won't persist across reboots. This playbook uses `overlayroot-chroot` to enable `docker.service` and `smbd.service` inside the base image, then starts them in the live overlay.

### Deployed Services

**EE Kanban Web** (`deploy_ee_kanban_sandbox.yml`): A systemd unit (`ee-kanban-web.service`) runs a Python HTTP server on port **8088**, serving static files from `/srv/ee-workspace/web`. A Samba share exposes the workspace directory with authenticated access for user `maynard`.

**Nginx Container** (`sandbox_nginx.yml`): Runs `nginx:alpine` in Docker, mapping host port **8088** to container port **80**. The playbook includes a health-check loop that polls the endpoint until it returns HTTP 200.

> **Note:** Both the Kanban web server and Nginx container target port 8088. Only one can bind at a time — they are likely used in different configurations or at different times.

---

## Deployment & Wiring

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (Python HTTP) | 8088 | TCP/HTTP |
| Nginx (Docker) | 8088→80 | TCP/HTTP |
| Samba (smbd) | 445 | TCP/SMB |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `multi-user.target` |
| `docker.service` | upstream | `multi-user.target` |
| `smbd.service` | upstream | `multi-user.target` |

### Boot & Persistence Flow

1. **Initramfs** loads [overlayroot](/glossary#overlayroot) hook → mounts [tmpfs](/glossary#tmpfs) overlay on read-only root.
2. **Kernel** applies `usb-storage.quirks` from `cmdline.txt` → ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) → mounts `/mnt/ssd`.
4. **[systemd](/glossary#systemd)** starts enabled services ([Docker](/glossary#docker), Samba) from the base image.
5. **Docker Compose** (if configured) launches containers from `/mnt/ssd/ee-kanban`.

### Drift & Remediation

With `drift: present` and `detected: unreachable`, the node needs to be brought online and a discovery pass run to reconcile defined vs. detected state. Once reachable, re-running the playbook suite in order (`sandbox-immutable.yml` → `setup_sandbox_ssd.yml` → `fix_sandbox_usb_quirk.yml` → `enable_sandbox_services.yml`) will restore the full stack.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts; faster and more durable than spinning disks. |
| **SCSI** | Small Computer System Interface — a command set and protocol standard for storage devices, including USB-attached drives. |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem; data is lost on reboot or power loss. |
| **overlayroot** | A Debian/Ubuntu mechanism that layers a writable overlay on top of a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points the OS should mount at boot. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **SMB / Samba** | Server Message Block — a network file-sharing protocol; Samba is

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:11 PM EST.*
