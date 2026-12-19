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
| `setup_sandbox_ssd.yml` | Format USB SSD, mount & persist fstab |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to `cmdline.txt` |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, then rebuilds the initramfs (`update-initramfs -u`) so the hook activates at boot.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, mounts it at `/mnt/ssd`, then uses `overlayroot-chroot` to persist the fstab entry inside the read-only base image.

**Service Persistence** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` alone won't survive. This playbook uses `overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'` to write enablement symlinks into the base image, then starts both services immediately.

**Nginx Container** (`sandbox_nginx.yml`): Ensures Docker is installed, adds user `maynard` to the `docker` group, then runs an `nginx:alpine` container mapping host port **8088** → container port **80**. A verification step polls `http://<host>:8088` until it returns HTTP 200.

**EE Kanban Deployment** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only) and creates a systemd unit `ee-kanban-web.service` that serves static HTML from `/srv/ee-workspace/web` via `python3 -m http.server` on port **8088**.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Nginx (container) | 8088 | HTTP |
| EE Kanban web | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both Nginx and EE Kanban target port 8088 — only one should be active at a time.

### Systemd Units

| Unit | Description |
|---|---|
| `docker.service` | Container runtime |
| `smbd.service` | Samba file server |
| `ee-kanban-web.service` | Static Kanban HTML server |

All units are enabled inside the overlayroot base image via `overlayroot-chroot` so they persist across reboots.

### Playbook Execution Order

1. `fix_sandbox_usb_quirk.yml` — apply USB quirk, reboot
2. `sandbox-immutable.yml` — install overlayroot, reboot
3. `setup_sandbox_ssd.yml` — format & mount SSD, persist fstab
4. `enable_sandbox_services.yml` — enable Docker & Samba
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploy web workload

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift**: all three defined roles are detected, status is `active`, and no services are defined in the profile (services are managed entirely through playbooks).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard operations, useful over USB where TRIM is unreliable. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **USB quirk** | A kernel parameter that forces a specific driver behavior for a given USB device ID, often to fix enumeration or speed issues. |
| **Samba / smbd** | A free reimplementation of SMB/CIFS file-sharing protocols, allowing Linux to share files with Windows, macOS, and other Linux systems. |
| **systemd** | The default init system and service manager on modern Linux distributions; manages startup, dependencies, and restarts of services. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines over SSH. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means the system matches its configuration exactly. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:11 PM EST.*
