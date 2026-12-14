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

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web.service`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only, no guest access
- **Permissions:** `0664` file / `0775` directory masks

### Docker & Service Persistence

Because the root filesystem is read-only, enabling services requires writing inside the persistent base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the systemd enable symlinks into the underlying read-only rootfs so they survive reboots.

### EE Kanban Web Service

A lightweight Python HTTP server serves static Kanban HTML files:

- **Unit:** `ee-kanban-web.service`
- **Working directory:** `/srv/ee-workspace/web`
- **ExecStart:** `python3 -m http.server 8088`
- **Restart policy:** `always`
- **User:** `maynard`

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on read-only base
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (`LABEL=ee-ssd`)
4. **systemd** starts Docker, Samba, and any enabled services

### Key Deployment Steps

| Step | Method |
|---|---|
| Install overlayroot | `sandbox-immutable.yml` → apt + config + initramfs rebuild |
| Format SSD | `setup_sandbox_ssd.yml` → ext4 with `nodiscard` |
| Persist fstab | `overlayroot-chroot` writes to base image |
| USB quirk | `fix_sandbox_usb_quirk.yml` → `cmdline.txt` edit + reboot |
| Enable services | `overlayroot-chroot` → `systemctl enable` |
| Deploy Nginx | `sandbox_nginx.yml` → Docker container, port 8088 |
| Deploy Kanban | `deploy_ee_kanban_sandbox.yml` → Samba + systemd web |

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node profile (`services.defined: []`), meaning service management is handled entirely through playbooks rather than the central profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the base OS immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally clean them. Disabled here (`nodiscard`) because USB enclosures often don't support it reliably. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device, working around enumeration or protocol bugs. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba (smbd)** | A service that implements the SMB/CIFS protocol, allowing Linux machines to share files with Windows, macOS, and other Linux systems. |
| **fstab** | `/etc/fstab` — a configuration file listing filesystems to mount at boot. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means the system matches its intended configuration exactly. |
| **Ansible playbook** | A YAML file defining a set of tasks to automate on remote hosts. |
| **Docker container** | A lightweight, isolated process packaged with its dependencies, running on top of the host kernel. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in containers. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:44 AM EST.*
