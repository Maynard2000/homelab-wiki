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
| `setup_sandbox_ssd.yml` | Format USB SSD, persist fstab |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk, reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service Configurations

**EE Kanban Web Server** — A systemd unit (`ee-kanban-web.service`) runs a Python HTTP server on **port 8088**, serving static files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Samba Share** — An authenticated share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and standard `0664`/`0775` masks.

**Nginx Container** — A Docker container (`nginx_sandbox`) runs `nginx:alpine` with host port **8088** mapped to container port 80, restart policy `unless-stopped`.

### Working Inside the Immutable Root

Because the root is read-only, persistent system changes (enabling services, fstab entries) must be written into the base image using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This chroots into the underlying read-only layer so changes survive reboots.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `python3 -m http.server 8088` | `multi-user.target` |
| `docker.service` | Docker daemon | enabled via overlayroot-chroot |
| `smbd.service` | Samba daemon | enabled via overlayroot-chroot |

### Playbook Execution Order

1. **`fix_sandbox_usb_quirk.yml`** — Patches `cmdline.txt`, reboots to apply kernel USB quirk.
2. **`sandbox-immutable.yml`** — Installs overlayroot, writes config, rebuilds initramfs.
3. **`setup_sandbox_ssd.yml`** — Formats SSD, mounts at `/mnt/ssd`, persists fstab via `overlayroot-chroot`.
4. **`enable_sandbox_services.yml`** — Enables Docker and Samba in the base image, starts them, launches `ee-kanban` via `docker compose up -d` from `/mnt/ssd/ee-kanban`.
5. **`sandbox_nginx.yml`** — Ensures Docker, deploys Nginx container, verifies HTTP 200 on port 8088.
6. **`deploy_ee_kanban_sandbox.yml`** — Configures Samba share and Kanban web systemd unit.

### Drift Status

Node status is **active** with **zero drift** — all defined roles match detected reality. No services are formally registered in the node YAML (`services.defined: []`), meaning service state is managed entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device that doesn't enumerate correctly by default. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **SMB / smbd** | Server Message Block — a network file-sharing protocol; `smbd` is the Linux daemon that serves shares. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment. |
| **overlayroot-chroot** | A command that enters the underlying read-only base image so persistent changes can be made despite the immutable overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:58 AM EST.*
