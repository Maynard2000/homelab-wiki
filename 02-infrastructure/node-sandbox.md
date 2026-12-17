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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD persistently |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service Configurations

**EE Kanban Web Server** — A systemd unit (`ee-kanban-web.service`) runs a Python HTTP server on port **8088**, serving static HTML from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Samba Share** — An authenticated share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and standard `0664/0775` masks.

**Nginx Container** — A Docker container (`nginx_sandbox`) runs `nginx:alpine` with host port **8088** mapped to container port 80, using `restart_policy: unless-stopped`.

### Working Inside the Immutable Root

Because the root filesystem resets on reboot, persistent configuration changes must be written into the **base image** using `overlayroot-chroot`. The pattern used across playbooks:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This chroots into the underlying read-only base, allowing `fstab` entries, systemd enables, and package installs to survive reboots.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Nginx (Docker) | 8088 | HTTP |
| EE Kanban Web | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both Nginx and EE Kanban web target port 8088 — only one should be active at a time.

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `network.target` |
| `docker.service` | system | enabled via overlayroot-chroot |
| `smbd.service` | system | enabled via overlayroot-chroot |

### Deployment Sequence

The correct provisioning order for a fresh sandbox:

1. **`fix_sandbox_usb_quirk.yml`** — Patch `cmdline.txt`, reboot to apply USB quirk.
2. **`setup_sandbox_ssd.yml`** — Format SSD, mount at `/mnt/ssd`, persist fstab via `overlayroot-chroot`.
3. **`sandbox-immutable.yml`** — Install overlayroot, write config, rebuild initramfs, reboot.
4. **`enable_sandbox_services.yml`** — Enable Docker & Samba in base image, start containers from `/mnt/ssd/ee-kanban`.
5. **`sandbox_nginx.yml`** or **`deploy_ee_kanban_sandbox.yml`** — Deploy web services as needed.

### Drift Status

The node reports **zero drift** — all defined roles match detected state, and the node is confirmed `active`. No services are formally defined in the node YAML (services are managed at the playbook level rather than declared in the inventory profile).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable by default. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux filesystem for hard drives and SSDs. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which data blocks are no longer in use so it can internally clean them. `nodiscard` disables this, often needed over USB bridges that don't support TRIM. |
| **USB quirk** | A kernel-level workaround for devices that don't enumerate or behave correctly with default drivers. Applied via `usb-storage.quirks=` in the kernel command line. |
| **fstab** | Filesystem Table (`/etc/fstab`) — a config file listing which storage devices to mount at boot and where. |
| **Samba (smbd)** | A free reimplementation of SMB/CIFS networking protocols, allowing Linux machines to share files with Windows, macOS, and other Linux systems. |
| **systemd** | The default init system and service manager on modern Linux — responsible for starting, stopping, and managing daemons. |
| **Docker** | A platform for running applications in isolated containers — lightweight, portable environments that share the host kernel. |
| **Ansible playbook** | A YAML file defining a sequence of automation tasks to configure or deploy software on remote machines. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node. Zero drift means reality matches intent. |
| **overlayroot-chroot** | A command that enters the underlying base filesystem beneath the overlay, allowing persistent edits that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:39 PM EST.*
