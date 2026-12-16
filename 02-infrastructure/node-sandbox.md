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
| `setup_sandbox_ssd.yml` | Format & persist USB SSD mount |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service Configurations

**EE Kanban Web Server** — A static HTTP server (`python3 -m http.server`) on port **8088**, managed by `ee-kanban-web.service`. It serves files from `/srv/ee-workspace/web` under user `maynard` with `Restart=always`.

**Samba Share** — An authenticated share `[ee-workspace]` at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

**Nginx Container** — A Docker container (`nginx:alpine`) named `nginx_sandbox` mapping host port **8088** to container port **80**, with `restart_policy: unless-stopped`.

### Working Inside the Read-Only Root

Because the root is immutable, enabling services requires writing into the **base image** via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This ensures the `enable` symlinks persist across reboots. The fstab entry for the SSD is similarly persisted this way.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx Container | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `multi-user.target` |
| `docker.service` | system | enabled via overlayroot-chroot |
| `smbd.service` | system | enabled via overlayroot-chroot |

### Playbook Execution Order

1. **`fix_sandbox_usb_quirk.yml`** — Patches `cmdline.txt`, reboots (120 s timeout).
2. **`sandbox-immutable.yml`** — Installs `overlayroot`, writes `/etc/overlayroot.conf`, rebuilds initramfs.
3. **`setup_sandbox_ssd.yml`** — Formats `/dev/sda1`, mounts to `/mnt/ssd`, persists fstab via `overlayroot-chroot`.
4. **`enable_sandbox_services.yml`** — Enables Docker & Samba in base image, starts them, launches `ee-kanban` via `docker compose up -d` from `/mnt/ssd/ee-kanban`.
5. **`sandbox_nginx.yml`** — Ensures Docker installed, adds `maynard` to docker group, runs Nginx container, verifies HTTP 200 on port 8088.
6. **`deploy_ee_kanban_sandbox.yml`** — Configures Samba share, deploys `ee-kanban-web.service`, restarts handlers.

### Drift Status

The node reports **zero drift** — all defined roles match detected roles, and status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative service entries.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SMB / smbd** | Server Message Block — a network file-sharing protocol; `smbd` is the Linux daemon that serves shares. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use; `nodiscard` disables it (useful over USB where TRIM may be unreliable). |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:07 AM EST.*
