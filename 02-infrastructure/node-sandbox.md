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

### Key Service Configurations

**EE Kanban Web Server** (`deploy_ee_kanban_sandbox.yml`): A systemd unit (`ee-kanban-web.service`) runs a Python 3 HTTP server on port **8088**, serving static files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Samba Share** (`deploy_ee_kanban_sandbox.yml`): An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`.

**Nginx Container** (`sandbox_nginx.yml`): A Docker container (`nginx_sandbox`) runs `nginx:alpine`, mapping host port **8088** to container port **80**. The playbook includes a health-check loop that polls until HTTP 200 is returned.

### Overlayroot-Chroot Pattern

Because the root filesystem is read-only, services that need persistent state (Docker, Samba) must be enabled *inside* the overlay using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This pattern is used in both `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` (for fstab persistence).

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Nginx (Docker) | 8088 | HTTP |
| EE Kanban Web | 8088 | HTTP |
| Samba (smbd) | 139/445 | SMB |

> **Note:** Both Nginx and EE Kanban Web target port 8088. Only one should be active at a time, or they will conflict.

### Systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web` | `/etc/systemd/system/` | `deploy_ee_kanban_sandbox.yml` |
| `docker` | system default | `enable_sandbox_services.yml` |
| `smbd` | system default | `enable_sandbox_services.yml` |

### Boot & Kernel Wiring

The USB quirk is injected into `/boot/firmware/cmdline.txt` by `fix_sandbox_usb_quirk.yml`, which uses a regex replace to prepend `usb-storage.quirks=174c:55aa:u` without duplicating it on re-runs. A reboot follows to apply the kernel parameter.

### Deployment Order

1. **`sandbox-immutable.yml`** — establish the immutable root
2. **`fix_sandbox_usb_quirk.yml`** — ensure USB SSD is reliably detected
3. **`setup_sandbox_ssd.yml`** — format, mount, and persist the SSD
4. **`enable_sandbox_services.yml`** — enable Docker & Samba via overlayroot-chroot
5. **`sandbox_nginx.yml`** or **`deploy_ee_kanban_sandbox.yml`** — deploy web services

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles are detected, status is `active`, and no services are defined in the profile (services are managed entirely through playbooks).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux filesystem for hard drives and SSDs. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, helping maintain performance. Disabled here (`nodiscard`) because USB enclosures often don't support it. |
| **SMB / Samba** | Server Message Block protocol / Samba — the Linux implementation for file sharing over a network (Windows-style shares). |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Ansible** | An automation tool that configures servers using YAML playbooks — no agent required on the target. |
| **drift** | The difference between what is *defined* (intended config) and what is *detected* (actual running state). Zero drift means perfect alignment. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device, often to fix enumeration or compatibility issues. |
| **overlayroot-chroot** | A command that enters the persistent (non-overlay) root environment, allowing changes to survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:44 AM EST.*
