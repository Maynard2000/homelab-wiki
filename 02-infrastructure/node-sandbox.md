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
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088→80 | Docker container |
| EE Kanban web | 8088 | systemd + Python |
| Samba (`smbd`) | — | System service |
| Docker | — | System service |

> **Note:** Both Nginx and EE Kanban web bind to port 8088 — only one can be active at a time.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share for user `maynard`:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** `maynard` only, no guest access
- **Permissions:** `0664` file / `0775` directory masks

### Docker & Service Persistence

Because the root filesystem is read-only, enabling services requires writing inside the overlay's base layer via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the systemd symlinks into the persistent base image so services survive reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook → mounts tmpfs overlay
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (`LABEL=ee-ssd`)
4. **systemd** starts enabled services: `docker`, `smbd`

### Key Deployment Steps

| Step | Command / Method |
|---|---|
| Install overlayroot | `apt install overlayroot` |
| Configure overlay | Write `/etc/overlayroot.conf` |
| Activate hook | `update-initramfs -u` |
| Format SSD | `mkfs.ext4 -L ee-ssd -E nodiscard` |
| Persist fstab | `overlayroot-chroot` + append |
| Enable services | `overlayroot-chroot` + `systemctl enable` |
| Deploy Nginx | `docker run` on port 8088 |

### Nginx Container Deployment

The `sandbox_nginx.yml` playbook handles the full lifecycle:

1. Installs `docker.io` if absent
2. Adds user `maynard` to the `docker` group
3. Starts Docker service
4. Pulls and runs `nginx:alpine` with port mapping `8088:80`
5. Verifies HTTP 200 response with retries (10 attempts, 2s delay)

### EE Kanban Web Service

A dedicated systemd unit (`ee-kanban-web.service`) serves static Kanban HTML files:

- **User:** `maynard`
- **Working directory:** `/srv/ee-workspace/web`
- **ExecStart:** `python3 -m http.server 8088`
- **Restart policy:** `always`

The `enable_sandbox_services.yml` playbook also launches a Docker Compose stack from `/mnt/ssd/ee-kanban` for containerized Kanban deployments.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **SSD** | Solid State Drive — persistent flash-based storage. |
| **USB quirk** | A kernel parameter that forces specific behavior for a USB device (here, ensuring reliable enumeration of the ASMedia bridge). |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because it's unreliable over USB. |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **systemd** | The init system and service manager used by modern Linux distributions. |
| **Samba / smbd** | A service that provides file sharing over the SMB/CIFS protocol, allowing Linux machines to share files with Windows and other systems. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Ansible playbook** | A YAML file containing a list of tasks to automate configuration management on remote hosts. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means the system matches its declared configuration. |
| **`overlayroot-chroot`** | A command that enters the persistent base layer of the overlay filesystem, allowing writes that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:08 PM EST.*
