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
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd + Python HTTP |
| Samba (`smbd`) | — | Authenticated share |
| Docker | — | Container runtime |

> **Note:** Both Nginx and EE Kanban web target port **8088**. Only one can bind at a time; the other must be stopped or remapped before starting the second.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`:

- **Share name:** `ee-workspace`
- **Access:** user `maynard` only (no guest)
- **Permissions:** `create mask 0664`, `directory mask 0775`
- **Force user:** `maynard`

### Docker & Overlayroot Interaction

Because the root filesystem is read-only, systemd services must be enabled *inside* the persistent base image using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the enable symlinks into the underlying read-only layer so they survive reboots.

### EE Kanban Web Service

A dedicated systemd unit (`ee-kanban-web.service`) serves static Kanban HTML files:

- **Working directory:** `/srv/ee-workspace/web`
- **ExecStart:** `/usr/bin/python3 -m http.server 8088`
- **User:** `maynard`
- **Restart policy:** `always`

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, EE Kanban web.

### Key Deployment Commands

| Action | Command |
|---|---|
| Apply immutable root | `ansible-playbook sandbox-immutable.yml` |
| Patch base OS | `ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled` |
| Format SSD | `ansible-playbook setup_sandbox_ssd.yml` |
| Fix USB enumeration | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Enable services | `ansible-playbook enable_sandbox_services.yml` |
| Deploy Nginx | `ansible-playbook sandbox_nginx.yml` |
| Deploy Kanban | `ansible-playbook deploy_ee_kanban_sandbox.yml` |

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected state. No services are formally registered in the profile's service list (the `services` array is empty), meaning service state is managed entirely through playbooks rather than the central inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel early in boot to prepare the real root. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the file listing filesystems to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software providing file-sharing services over SMB/CIFS protocol (Windows-compatible network shares). |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker** | A platform for running applications in isolated containers. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure systems over SSH. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node. |
| **USB quirk** | A kernel flag that forces specific USB device behavior (here, `u` = ignore UAS driver for stability). |
| **`overlayroot-chroot`** | A helper that lets you run commands inside the persistent base image despite the active overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:20 AM EST.*
