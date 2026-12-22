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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its initial registration cycle.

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
| `sandbox_nginx.yml` | Dockerized Nginx container |

### Key Services & Ports

| Service | Port | Type |
|---|---|---|
| `ee-kanban-web` | 8088 | systemd (Python HTTP) |
| Nginx (`nginx_sandbox`) | 8088→80 | Docker container |
| Samba (`smbd`) | 445 | systemd |
| Docker | — | systemd |

The **EE Kanban web server** (`ee-kanban-web.service`) runs as user `maynard`, serves static HTML from `/srv/ee-workspace/web` on port **8088**, and restarts on failure. A Samba share (`[ee-workspace]`) exposes `/srv/ee-workspace` with authenticated access for `maynard` only.

The **Nginx container** (`nginx_sandbox`) runs `nginx:alpine` with port mapping `8088:80` and a restart policy of `unless-stopped`.

### Working Inside the Immutable Root

Because the root filesystem resets on reboot, persistent configuration changes must be written into the **base image** using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes systemd enable symlinks into the underlying read-only rootfs so they survive reboots. The same technique is used in `setup_sandbox_ssd.yml` to persist the `/etc/fstab` entry for the USB SSD mount.

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted in base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Deployment Order

When provisioning a fresh sandbox, playbooks should be applied in this sequence:

1. `fix_sandbox_usb_quirk.yml` — ensures USB SSD is reliably detected (reboots).
2. `sandbox-immutable.yml` — installs overlayroot, rebuilds initramfs (reboots).
3. `setup_sandbox_ssd.yml` — formats and mounts the SSD, persists fstab.
4. `enable_sandbox_services.yml` — enables Docker and Samba in base image.
5. `deploy_ee_kanban_sandbox.yml` — configures Samba share and Kanban web service.
6. `sandbox_nginx.yml` — deploys Dockerized Nginx (optional, port conflict with Kanban).

> **Note:** Both `ee-kanban-web` and `sandbox_nginx` bind host port **8088**. Only one can run at a time unless the port mapping is changed.

### Drift & Remediation

Current drift (`defined: active`, `detected: unreachable`) means discovery cannot confirm the node's state. Bringing it online requires verifying network connectivity, SSH access, and re-running discovery to populate the `detected` fields in the node YAML.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection. |
| **SMB / Samba** | Server Message Block protocol / Samba — file-sharing services allowing Linux to interoperate with Windows-style network shares. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **drift** | A mismatch between defined (desired) state and detected (actual) state in the homelab inventory. |
| **UDM** | Unmanaged Device — a node not yet registered or confirmed by discovery. |
| **SSD** | Solid-State Drive — non-volatile flash storage with no moving parts. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:49 AM EST.*
