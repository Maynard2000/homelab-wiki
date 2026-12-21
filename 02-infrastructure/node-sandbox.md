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
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| `ee-kanban-web` | 8088 | systemd (Python HTTP) |
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| Samba (`smbd`) | 445 | systemd |
| Docker | — | systemd |

The `ee-kanban-web` service runs a static Python HTTP server from `/srv/ee-workspace/web` under user `maynard`. The Nginx container (`nginx:alpine`) maps host port 8088 to container port 80. Both target port 8088, so they cannot run simultaneously without a port conflict.

### Samba Share

The `ee-workspace` share is configured in `/etc/samba/smb.conf` with authenticated access only (`guest ok = no`, `valid users = maynard`). Files are created with mask `0664` and directories with `0775`, enforcing group-write collaboration.

### Working Inside the Immutable Root

Because the root filesystem resets on reboot, persistent configuration changes must be written into the **base image** using `overlayroot-chroot`. The `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` playbooks both use this pattern:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the [systemd](/glossary#systemd) enable symlinks into the read-only base layer so they survive reboots.

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key Deployment Steps

- **USB quirk**: `fix_sandbox_usb_quirk.yml` prepends the quirk string to `/boot/firmware/cmdline.txt` and reboots (120 s timeout).
- **SSD setup**: `setup_sandbox_ssd.yml` formats `/dev/sda1` as ext4 (`-L ee-ssd -E nodiscard`), mounts it, then persists the fstab entry inside the base image via `overlayroot-chroot`.
- **Immutable config**: `sandbox-immutable.yml` installs `overlayroot`, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`).
- **Kanban deploy**: `deploy_ee_kanban_sandbox.yml` configures Samba and creates the `ee-kanban-web.service` systemd unit.
- **Nginx deploy**: `sandbox_nginx.yml` installs Docker, adds `maynard` to the `docker` group, runs `nginx:alpine` with `restart_policy: unless-stopped`, and verifies HTTP 200 on port 8088.

### Drift & Remediation

With `drift: present` and `detected: unreachable`, the node needs to be brought online and re-discovered. Once reachable, running the full playbook suite in order (`sandbox-immutable` → `fix_sandbox_usb_quirk` → `setup_sandbox_ssd` → `enable_sandbox_services` → `deploy_ee_kanban_sandbox`) will restore the intended state and clear drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, enabling immutability. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, allowing internal garbage collection. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol, compatible with Windows. |
| **drift** | A mismatch between the operator-defined desired state and the machine-detected actual state. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote systems over SSH. |
| **Docker** | A platform for running applications in isolated containers using OS-level virtualization. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:27 PM EST.*
