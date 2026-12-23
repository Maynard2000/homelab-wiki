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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed a discovery cycle.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Docker-based Nginx container |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, then rebuilds the initramfs (`update-initramfs -u`) so the hook activates at boot. The overlay mode is parameterised — pass `-e overlay_mode=disabled` to make persistent changes.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. Creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot` — a chroot into the underlying rootfs beneath the overlay.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex guard that avoids duplication, then reboots with a 120-second timeout.

**Service Persistence** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` alone won't survive reboot. This playbook uses `overlayroot-chroot` to enable `docker.service` and `smbd.service` inside the base image, then starts them in the live overlay. It also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | `8088` | Docker container |
| EE Kanban Web | `8088` | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | `445` | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban Web target port `8088`. They are likely alternative deployments — only one should be active at a time.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, create mask `0664`, and directory mask `0775`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the [overlayroot](/glossary#overlayroot) hook → read-only base + [tmpfs](/glossary#tmpfs) overlay.
2. **Kernel** applies USB quirk from `cmdline.txt` → ASMedia SSD enumerates reliably.
3. **systemd** mounts `/mnt/ssd` via fstab entry (persisted in base image).
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Systemd Units

The `ee-kanban-web.service` unit runs as user `maynard`, serves from `{{ workspace_dir }}/web` on port `8088` via Python's built-in HTTP server, and is configured with `Restart=always`.

### Applying Changes

Because the root resets on reboot, all configuration changes must be persisted in one of two places:

- **Base image** (via `overlayroot-chroot`): fstab entries, systemd unit files, enabled services.
- **USB SSD** (`/mnt/ssd`): application data, Docker Compose stacks, workspace files.

To modify the base OS:

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, make changes, then re-enable overlay
ansible-playbook sandbox-immutable.yml
```

### Drift & Remediation

Current drift (`defined: active` vs `detected: unreachable`) means discovery cannot confirm the node's state. Bringing it back online and re-running discovery will populate the `detected` roles and services fields, clearing drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary Filesystem — a filesystem that lives in RAM; contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended Filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB bridges often don't support it reliably. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **SMB / Samba** | Server Message Block protocol / Samba — the Linux implementation for file and print sharing over a network. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:54 PM EST.*
