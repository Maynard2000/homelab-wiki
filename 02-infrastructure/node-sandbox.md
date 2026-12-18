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

### Key Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | systemd, auth: `maynard` |
| Docker | — | systemd, enabled via overlay |

> **Note:** Both Nginx and EE Kanban web bind to port **8088** — only one can run at a time. The Nginx container (`nginx_sandbox`) and the Python `http.server` Kanban service (`ee-kanban-web`) are mutually exclusive on this port.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`:

- **Share name:** `ee-workspace`
- **Valid user:** `maynard` (forced)
- **Permissions:** `0664` files, `0775` directories
- **Guest access:** disabled

### Docker Workloads

The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to persistently enable Docker and Samba inside the read-only base image. It also starts the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook — root becomes tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (`LABEL=ee-ssd`).
4. **Services** start: Docker, Samba, and any enabled units.

### Playbook Execution Order

For initial provisioning, run in this sequence:

```bash
# 1. Fix USB enumeration (reboots)
ansible-playbook fix_sandbox_usb_quirk.yml

# 2. Format & mount SSD
ansible-playbook setup_sandbox_ssd.yml

# 3. Enable services in persistent base
ansible-playbook enable_sandbox_services.yml

# 4. Deploy workloads
ansible-playbook sandbox_nginx.yml
# or
ansible-playbook deploy_ee_kanban_sandbox.yml
```

### Overlayroot Management

To patch the base OS (e.g., install a package permanently):

```bash
# Disable overlay
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# Reboot, make changes, then re-enable
ansible-playbook sandbox-immutable.yml -e overlay_mode=tmpfs:size=1536m
```

The `sandbox-immutable.yml` playbook rebuilds the initramfs (`update-initramfs -u`) only when the overlay config actually changes, avoiding unnecessary boot-time overhead.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected reality. No services are formally defined in the node YAML (`services.defined: []`), meaning workloads are managed ad-hoc via playbooks rather than declared in the infrastructure profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device (by vendor:product ID) to work around enumeration or protocol issues. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points the OS should mount at boot. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, allowing internal garbage collection. Often disabled over USB. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba (smbd)** | A free reimplementation of SMB/CIFS networking protocols, allowing Linux to share files with Windows and other systems. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift means the system matches its configuration exactly. |
| **Ansible playbook** | A YAML file containing a list of tasks and configurations to apply to target hosts. |
| **overlayroot-chroot** | A command that enters the persistent base filesystem (bypassing the active overlay), allowing permanent changes to survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:59 AM EST.*
