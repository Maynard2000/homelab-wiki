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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk to cmdline.txt |
| `enable_sandbox_services.yml` | Enable Docker & Samba in read-only rootfs |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time; the other must be stopped or remapped.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (guest access disabled)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

### Docker Workloads

The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to enable Docker and Samba inside the persistent base image, then starts them in the live overlay. A Docker Compose stack (`ee-kanban`) is launched from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** — overlayroot hook activates tmpfs overlay on root
2. **Kernel** — USB quirk `174c:55aa:u` forces the ASMedia bridge into UAS mode
3. **systemd** — mounts `/mnt/ssd` via `LABEL=ee-ssd` from fstab
4. **Services** — Docker, Samba, and web services start

### Key systemd Units

**`ee-kanban-web.service`** — serves static Kanban HTML files:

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

### Playbook Execution Order

For a fresh sandbox build, run playbooks in this sequence:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `sandbox-immutable.yml` — overlayroot + initramfs rebuild
3. `setup_sandbox_ssd.yml` — format, mount, persist fstab
4. `enable_sandbox_services.yml` — Docker & Samba enabled
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — web workload

### Drift Status

| Field | Value |
|---|---|
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | none |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents live only until reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, discarding all changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which blocks are no longer in use. `nodiscard` disables it, common over USB where TRIM support is unreliable. |
| **UAS** | USB Attached SCSI — a protocol enabling faster, command-queued USB storage; the quirk forces this mode for the ASMedia bridge. |
| **fstab** | Filesystem table (`/etc/fstab`) — lists devices and mount points the OS should mount at boot. |
| **Samba / smbd** | Samba provides file-sharing over SMB/CIFS protocol; `smbd` is the daemon that handles file share requests. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols originally from Windows, widely supported on Linux. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **drift** | The difference between defined (desired) state and detected (actual) state in infrastructure management. |
| **Ansible playbook** | A YAML file containing ordered tasks that Ansible executes on target hosts to configure or deploy software. |
| **overlayroot-chroot** | A command that enters the persistent base image (below the overlay) so changes survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:38 PM EST.*
