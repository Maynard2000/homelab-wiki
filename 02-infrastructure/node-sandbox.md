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
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

> **Note:** Both Nginx and EE Kanban web bind to port **8088** — they cannot run simultaneously. The Nginx container (`sandbox_nginx.yml`) and the Python `http.server` Kanban service (`deploy_ee_kanban_sandbox.yml`) conflict on this port.

### Samba Share: `ee-workspace`

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Docker & Container Management

Docker is enabled inside the immutable rootfs using `overlayroot-chroot` to write systemd enablement into the persistent base layer. The `enable_sandbox_services.yml` playbook also starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads `overlayroot` hook → mounts tmpfs overlay on read-only SD card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt` → ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd` with `noatime,nofail`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Playbook Execution Order

For a fresh sandbox build, run in this sequence:

1. `fix_sandbox_usb_quirk.yml` — apply USB quirk, reboot
2. `sandbox-immutable.yml` — install overlayroot, reboot
3. `setup_sandbox_ssd.yml` — format SSD, persist fstab via `overlayroot-chroot`
4. `enable_sandbox_services.yml` — enable Docker & Samba in base layer
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploy web service

### Persisting Changes on an Immutable Root

Because the root resets on reboot, any systemd unit or config that must survive requires writing into the base layer via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

The `setup_sandbox_ssd.yml` playbook uses this pattern to append the SSD fstab entry. The `enable_sandbox_services.yml` playbook uses it for service enablement.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all three defined roles are detected, status is `active`, and no services are defined in the profile (services are managed entirely through playbooks).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code |
| **tmpfs** | Temporary file system — a RAM-backed filesystem; contents are lost on reboot |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, enabling immutability |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root |
| **fstab** | Filesystem table (`/etc/fstab`) — lists devices and mount points the OS should mount at boot |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which blocks are no longer in use; `nodiscard` disables it (useful over USB) |
| **USB quirk** | A kernel flag that works around device-specific enumeration or protocol issues |
| **systemd** | The init system and service manager for modern Linux distributions |
| **Samba / smbd** | Software providing file-sharing services (SMB/CIFS protocol) on Linux; `smbd` is the daemon |
| **Ansible playbook** | A YAML file defining automation tasks and configurations to apply to target hosts |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML manifest |
| **Drift** | The difference between defined (desired) state and detected (actual) state in infrastructure |
| **`overlayroot-chroot`** | A command that enters the persistent base layer of an overlayroot system, allowing writes that survive reboot |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:45 AM EST.*
