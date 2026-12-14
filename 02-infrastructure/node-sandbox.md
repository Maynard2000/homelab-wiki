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
| `fix_sandbox_usb_quirk.yml` | Apply kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd + Python HTTP |
| Samba (`smbd`) | — | System service |
| Docker | — | System service |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; the other must be stopped or the port reassigned.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (guest access disabled)
- **Permissions:** `0664` file mask, `0775` directory mask

### Docker & Overlayroot Interaction

Because the root filesystem is read-only, enabling services requires writing inside the persistent base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures systemd unit symlinks persist across reboots in the base image, not the ephemeral overlay.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on root
2. **Kernel** applies USB quirk from `cmdline.txt` → ASMedia SSD enumerated
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`

### Key systemd Units

**`ee-kanban-web.service`** — static file server for Kanban HTML:

```ini
[Unit]
Description=EE Kanban Static Web Server
After=network.target

[Service]
User=maynard
WorkingDirectory=/srv/ee-workspace/web
ExecStart=/usr/bin/python3 -m http.server 8088
Restart=always

[Install]
WantedBy=multi-user.target
```

### Nginx Container Deployment

The `sandbox_nginx.yml` playbook handles the full lifecycle:

1. Installs `docker.io` package
2. Adds user `maynard` to `docker` group
3. Starts Docker service
4. Runs `nginx:alpine` container with `8088:80` port mapping
5. Verifies HTTP 200 response with retry loop (10 attempts, 2s delay)

### SSD Setup Flow

The `setup_sandbox_ssd.yml` playbook executes in order:

1. Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`
2. Creates `/mnt/ssd` directory in the active overlay
3. Mounts immediately via `ansible.posix.mount`
4. Persists fstab entry inside the base image using `overlayroot-chroot`

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and status is `active` across defined, detected, and future states. No loaded models are registered on this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **fstab** | `/etc/fstab` — the system file listing filesystems to mount at boot. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **SMB / smbd** | Server Message Block — a network file-sharing protocol; `smbd` is the Samba daemon that serves shares. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **quirk (USB)** | A kernel-level override that changes how a specific USB device is handled, often to fix enumeration or protocol issues. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable configuration files and automation. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:25 AM EST.*
