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

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of Ansible playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx reverse proxy |

### Key Services

**Docker** is enabled inside the overlay root via `overlayroot-chroot`, which writes systemd enable links into the persistent base image. The `enable_sandbox_services.yml` playbook also starts Docker and Samba immediately after enabling.

**Samba** provides an authenticated file share (`[ee-workspace]`) at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

**EE Kanban Web** runs as a systemd service (`ee-kanban-web.service`) executing `python3 -m http.server` on port **8088**, serving static HTML from `/srv/ee-workspace/web`.

**Nginx** is deployed as a Docker container (`nginx:alpine`) also mapped to host port **8088** — note this conflicts with the Kanban web server if both are active simultaneously. The Nginx playbook includes a verification step that polls `http://<host>:8088` until it returns HTTP 200.

### Overlayroot Configuration

The `/etc/overlayroot.conf` written by `sandbox-immutable.yml`:

```
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After writing this file, the playbook rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at the earliest boot stage.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

- **`ee-kanban-web.service`** — `Type=simple`, user `maynard`, `Restart=always`, `WantedBy=multi-user.target`. Created by `deploy_ee_kanban_sandbox.yml`.
- **`docker.service`** and **`smbd.service`** — enabled via `overlayroot-chroot` in `enable_sandbox_services.yml` to persist across reboots.

### Playbook Execution Order

1. `fix_sandbox_usb_quirk.yml` — apply kernel quirk, reboot
2. `sandbox-immutable.yml` — install overlayroot, reboot
3. `setup_sandbox_ssd.yml` — format SSD, mount, persist fstab
4. `enable_sandbox_services.yml` — enable Docker/Samba in base image
5. `deploy_ee_kanban_sandbox.yml` — Samba share + Kanban web
6. `sandbox_nginx.yml` — Dockerized Nginx (optional, port conflict)

### Docker Compose

The `enable_sandbox_services.yml` playbook runs `docker compose up -d` from `/mnt/ssd/ee-kanban`, indicating a compose file lives on the persistent SSD for containerized workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at reboot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SMB / Samba** | Server Message Block protocol; Samba is the open-source implementation enabling file sharing between Linux and Windows. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the file listing filesystems to mount at boot. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **drift** | A mismatch between defined (intended) state and detected (actual) state in the homelab inventory. |
| **overlayroot-chroot** | A utility that enters the persistent base image as a chroot, allowing writes to survive the next reboot. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:28 PM EST.*
