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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share & Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088→80 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native service |
| Docker | — | Native service |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time; they serve different purposes and are not meant to run simultaneously.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** User `maynard` only, no guest access
- **Permissions:** `0664` file mask, `0775` directory mask

### Docker & Service Persistence

Because the root filesystem is read-only, enabling services requires writing into the **base image** via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this technique to persistently enable `docker.service` and `smbd.service` inside the underlying rootfs, then starts them in the live overlay.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted in base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Enabled services** (`docker`, `smbd`) start automatically.

### Key Deployment Steps

| Step | Command / Action |
|---|---|
| Patch base OS | `ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled` |
| Re-enable overlay | `ansible-playbook sandbox-immutable.yml` (default) |
| Apply USB quirk | `fix_sandbox_usb_quirk.yml` (reboots automatically) |
| Persist services | `enable_sandbox_services.yml` |
| Deploy Kanban | `deploy_ee_kanban_sandbox.yml` |

### Systemd Unit: EE Kanban Web

The Kanban static web server runs as a systemd unit (`ee-kanban-web.service`):

- **User:** `maynard`
- **Working directory:** `/srv/ee-workspace/web`
- **ExecStart:** `/usr/bin/python3 -m http.server 8088`
- **Restart policy:** `always`
- **Wanted by:** `multi-user.target`

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | Temporary File System — a filesystem that lives in RAM, offering fast reads/writes but losing data on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel parameter that forces specific behavior for a USB device (here, `:u` forces USB mass-storage transport instead of UAS). |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba / smbd** | Software providing file-sharing services (SMB/CIFS protocol) to other machines on the network. `smbd` is the daemon. |
| **Ansible playbook** | A YAML file defining automated tasks and configurations to apply to target hosts. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift means they match. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node on the network. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:23 PM EST.*
