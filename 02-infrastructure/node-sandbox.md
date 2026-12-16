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

### Key Service Configurations

**EE Kanban Web** runs as a systemd service (`ee-kanban-web.service`) serving static HTML from `/srv/ee-workspace/web` on port **8088** via Python's built-in HTTP server. It runs as user `maynard` with `Restart=always`.

**Samba** provides an authenticated share `[ee-workspace]` at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`.

**Nginx** is deployed as a Docker container (`nginx_sandbox`, image `nginx:alpine`) mapping host port **8088** to container port **80**, with `restart_policy: unless-stopped`.

### Service Persistence on Immutable Root

Because the root resets on reboot, Docker and Samba must be enabled *inside the base image* using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the systemd symlinks into the read-only base layer so they survive reboots. The `setup_sandbox_ssd.yml` playbook uses the same technique to persist the `/etc/fstab` entry for the USB SSD.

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
| `ee-kanban-web.service` | `simple` | `multi-user.target` |
| `docker.service` | system | enabled via chroot |
| `smbd.service` | system | enabled via chroot |

### Playbook Execution Order

1. **`fix_sandbox_usb_quirk.yml`** — patches `cmdline.txt`, reboots (120 s timeout)
2. **`sandbox-immutable.yml`** — installs overlayroot, writes config, rebuilds initramfs
3. **`setup_sandbox_ssd.yml`** — formats SSD, mounts at `/mnt/ssd`, persists fstab via chroot
4. **`enable_sandbox_services.yml`** — enables Docker + Samba in base image, starts `ee-kanban` via `docker compose up -d` from `/mnt/ssd/ee-kanban`
5. **`sandbox_nginx.yml`** — installs Docker, adds `maynard` to docker group, runs Nginx container, verifies HTTP 200 on port 8088
6. **`deploy_ee_kanban_sandbox.yml`** — configures Samba share, deploys Kanban web systemd unit

### Drift Status

The node YAML reports `drift: none` — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed before the real root filesystem is mounted. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which blocks are no longer in use so it can internally erase them. `nodiscard` disables this, often used over USB where TRIM isn't reliably supported. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or protocol bugs. |
| **SMB / smbd** | Server Message Block — a network file-sharing protocol. `smbd` is the daemon that serves SMB shares on Linux. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux; manages startup, dependencies, and restart policies for services. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node. Zero drift means reality matches intent. |
| **overlayroot-chroot** | A command that enters the *base* (read-only) filesystem layer rather than the active overlay, allowing persistent changes to survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:19 PM EST.*
