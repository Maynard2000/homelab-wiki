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

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | Native, auth share |
| Docker | — | Native, container runtime |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; they are mutually exclusive workloads.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`:

- **Share name:** `ee-workspace`
- **Access:** User `maynard` only (no guest access)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`
- **Force user:** `maynard`

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts Docker and launches an `ee-kanban` compose stack from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys a standalone `nginx:alpine` container with restart policy `unless-stopped`.

### Overlayroot-Chroot Pattern

Because the root is read-only, services that need persistent state (Docker, Samba) must be enabled **inside the overlay** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the systemd symlinks into the persistent base image rather than the ephemeral overlay.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads `overlayroot` hook → mounts tmpfs overlay on root
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`

### Key systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web` | `/etc/systemd/system/ee-kanban-web.service` | `network.target` |
| `docker` | Native package unit | Enabled via overlayroot-chroot |
| `smbd` | Native package unit | Enabled via overlayroot-chroot |

The `ee-kanban-web` unit runs `python3 -m http.server 8088` from `/srv/ee-workspace/web` under user `maynard` with `Restart=always`.

### Applying Changes

Since the root resets on reboot, all persistent changes require the `overlayroot-chroot` pattern. The standard workflow:

1. Run playbooks targeting `hosts: sandbox`
2. For persistent service enables, use `overlayroot-chroot` shell tasks
3. For fstab entries, append inside the chroot
4. Reboot to verify persistence

### Drift Status

Current state: **zero drift**. All three defined roles are detected, status is `active`, and no loaded models are reported.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (lost on reboot) |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection |
| **USB quirk** | A kernel flag that overrides default USB device behavior to fix enumeration or compatibility issues |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot |
| **systemd** | The init system and service manager used by most modern Linux distributions |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (Windows file-sharing standard) |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node |
| **Ansible playbook** | A YAML file describing automation tasks to configure or deploy software on remote hosts |
| **chroot** | Change root — temporarily changing the apparent root directory for a process; here used to write to the persistent base image |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:43 AM EST.*
