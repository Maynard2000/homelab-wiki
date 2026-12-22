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

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel quirk for ASMedia SSD |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx reverse proxy |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): The playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs via `update-initramfs -u` so the hook fires at boot. The overlay mode is parameterized — passing `-e overlay_mode=disabled` on the command line temporarily unlocks the root for maintenance.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. The mount is created in the active overlay and immediately mounted. Crucially, the fstab entry is persisted *inside the base image* using `overlayroot-chroot`, which enters the underlying read-only rootfs so the mount survives reboots.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex guard that avoids duplication, then reboots with a 120-second timeout.

**Services in Overlay** (`enable_sandbox_services.yml`): Because `systemctl enable` writes to the root filesystem, this playbook uses `overlayroot-chroot` to enable `docker.service` and `smbd.service` inside the base image. It then starts both services in the live overlay and launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**EE Kanban & Web** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share (`[ee-workspace]`) at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. A systemd unit `ee-kanban-web.service` runs a Python HTTP server on port **8088** serving static Kanban HTML from the workspace.

**Nginx** (`sandbox_nginx.yml`): Deploys a Dockerized `nginx:alpine` container mapped to host port **8088** (container port 80). The playbook verifies the container responds with HTTP 200 before completing.

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both the Kanban web server and Nginx bind to port 8088. Only one can be active at a time; they serve different purposes and should not run simultaneously.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the [overlayroot](/glossary#overlayroot) hook → mounts [tmpfs](/glossary#tmpfs) overlay on read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` → ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd` (`noatime,nofail`).
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Applying Changes

All playbooks target `hosts: sandbox` with `become: true`. Standard invocation:

```bash
ansible-playbook playbooks/sandbox-immutable.yml
ansible-playbook playbooks/setup_sandbox_ssd.yml
ansible-playbook playbooks/fix_sandbox_usb_quirk.yml
ansible-playbook playbooks/enable_sandbox_services.yml
```

To update the base OS image (e.g., install a new package permanently):

```bash
ansible-playbook playbooks/sandbox-immutable.yml -e overlay_mode=disabled
# reboot, make changes, then re-enable overlay
ansible-playbook playbooks/sandbox-immutable.yml
```

### Drift & Reconciliation

The node currently shows `drift: present` with `detected: unreachable`. Once the node is back online, a discovery pass should populate `roles.detected` and `services.detected` to match the defined state. Any mismatch will flag for manual review.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary filesystem — a filesystem that lives in RAM, offering fast reads/writes but no persistence across reboots. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay (tmpfs or disk) on top of a read-only root filesystem, discarding all changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **fstab** | Filesystem table (`/etc/fstab`) — a configuration file listing storage devices and their mount points, read by systemd at boot. |
| **Samba / smbd** | An open-source implementation of SMB/CIFS networking protocols, allowing Linux machines to share files and printers with Windows

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:06 PM EST.*
