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
| `enable_sandbox_services.yml` | Enable Docker & Samba in read-only rootfs |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service Configurations

**EE Kanban Web** runs as a systemd unit (`ee-kanban-web.service`) serving static HTML from `/srv/ee-workspace/web` via Python's built-in HTTP server on **port 8088**. It runs as user `maynard` with `Restart=always`.

**Samba** provides an authenticated share `[ee-workspace]` at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and standard `0664/0775` masks.

**Nginx** is deployed as a Docker container (`nginx_sandbox`, image `nginx:alpine`) mapping host port **8088** to container port 80, with `restart_policy: unless-stopped`.

### Working Inside the Read-Only Rootfs

Because the root is immutable, enabling services or editing persistent config files requires `overlayroot-chroot`. This command enters the base image's filesystem context so changes survive reboots:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

The same pattern is used to write the SSD fstab entry into the base image's `/etc/fstab`.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |
| Samba (smbd) | 139/445 | SMB |

> **Note:** Both the Kanban web server and Nginx container target port 8088 — only one should be active at a time.

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `network.target` |
| `docker.service` | system | enabled via overlayroot-chroot |
| `smbd.service` | system | enabled via overlayroot-chroot |

### Playbook Execution Order

A fresh sandbox build follows this sequence:

1. **`fix_sandbox_usb_quirk.yml`** — patches `cmdline.txt`, reboots (120 s timeout)
2. **`sandbox-immutable.yml`** — installs overlayroot, writes config, rebuilds initramfs, reboots
3. **`setup_sandbox_ssd.yml`** — formats `/dev/sda1`, mounts to `/mnt/ssd`, persists fstab via `overlayroot-chroot`
4. **`enable_sandbox_services.yml`** — enables Docker & Samba in the base image, starts them, launches `ee-kanban` via `docker compose up -d` from `/mnt/ssd/ee-kanban`
5. **`deploy_ee_kanban_sandbox.yml`** — configures Samba share and Kanban web systemd unit
6. **`sandbox_nginx.yml`** — (alternative) deploys Nginx container instead

### Drift Status

The node reports **zero drift**: all three roles are both defined and detected, status is `active` across defined/detected/future states, and no models are loaded.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — everything is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which blocks are no longer in use so it can internally clean them. `nodiscard` disables this, often used over USB where TRIM isn't reliably supported. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device (identified by vendor:product ID), often to fix enumeration or protocol issues. |
| **SMB / smbd** | Server Message Block — a network file-sharing protocol. `smbd` is the daemon that provides SMB shares on Linux. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points the OS should mount at boot. |
| **drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node. Zero drift means reality matches intent. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:04 PM EST.*
