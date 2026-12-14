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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, auth for `maynard` |
| Docker | — | Native, enabled via overlayroot-chroot |

The Nginx container maps host port **8088** to container port **80** with an `unless-stopped` restart policy. The EE Kanban static web server also binds to **8088** via a systemd unit (`ee-kanban-web.service`), serving files from `/srv/ee-workspace/web`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured:

- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (guest access denied)
- **Permissions:** `create mask 0664`, `directory mask 0775`

### Docker & Samba Persistence

Because the root filesystem is read-only, enabling services requires writing inside the overlay's persistent layer via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This ensures the enable-symlinks survive into the base image. The `setup_sandbox_ssd.yml` playbook uses the same technique to persist the `/mnt/ssd` fstab entry.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook — root becomes a tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `LABEL=ee-ssd` (fstab entry persisted in base).
4. **Services** start: Docker, smbd, ee-kanban-web.

### Key Playbook Workflows

**Initial setup order:**

1. `fix_sandbox_usb_quirk.yml` — patches `cmdline.txt`, reboots (120 s timeout).
2. `setup_sandbox_ssd.yml` — formats `/dev/sda1` ext4, mounts to `/mnt/ssd`, persists fstab via `overlayroot-chroot`.
3. `sandbox-immutable.yml` — installs `overlayroot`, writes `/etc/overlayroot.conf`, rebuilds initramfs.
4. `enable_sandbox_services.yml` — enables Docker & smbd inside the persistent layer, starts `ee-kanban` via `docker compose up -d`.

**OS update procedure:**

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, patch, then:
ansible-playbook sandbox-immutable.yml -e overlay_mode=tmpfs:size=1536m
```

### Node Status

| Field | Value |
|---|---|
| Registered | Yes |
| Drift | None |
| Loaded models | None |
| OS | Debian (ARM) |
| Init | systemd |
| Docker | Available |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **ext4** | Fourth Extended Filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the file listing filesystems to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **smbd** | The Samba daemon that provides file and print sharing over SMB/CIFS protocol. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols. |
| **Nginx** | A high-performance web server and reverse proxy. |
| **Docker** | A platform for running applications in isolated containers. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure systems over SSH. |
| **Drift** | The difference between defined (desired) state and detected (actual) state on a node. |
| **USB quirk** | A kernel flag that forces specific behavior for a USB device to work around hardware bugs. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:37 PM EST.*
