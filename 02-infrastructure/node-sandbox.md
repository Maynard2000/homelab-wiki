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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share & Kanban web server |

### Key Service Configurations

**EE Kanban Web Server** (`deploy_ee_kanban_sandbox.yml`): A systemd unit (`ee-kanban-web.service`) runs a Python 3 HTTP server on port **8088**, serving static files from `/srv/ee-workspace/web`. A companion Samba share (`[ee-workspace]`) exposes the same workspace directory to user `maynard` with read-write access.

**Nginx Container** (`sandbox_nginx.yml`): An `nginx:alpine` Docker container named `nginx_sandbox` maps host port **8088** to container port 80, with `unless-stopped` restart policy. The playbook verifies HTTP 200 response before completing.

**Overlayroot Configuration** (`sandbox-immutable.yml`): Writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`, then rebuilds the initramfs via `update-initramfs -u`.

### Working Inside the Immutable Root

Because the root is read-only, persistent system changes (enabling services, editing `/etc/fstab`) must be written into the base image using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This pattern is used in `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` to persist fstab entries and service enablement across reboots.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban web (Python) | 8088 | HTTP |
| Nginx container | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `multi-user.target` |
| `docker.service` | system | enabled via overlayroot-chroot |
| `smbd.service` | system | enabled via overlayroot-chroot |

### Playbook Execution Order

1. **`fix_sandbox_usb_quirk.yml`** — Patch `cmdline.txt`, reboot to apply USB quirk.
2. **`sandbox-immutable.yml`** — Install overlayroot, configure tmpfs overlay, rebuild initramfs.
3. **`setup_sandbox_ssd.yml`** — Format SSD, mount at `/mnt/ssd`, persist fstab via `overlayroot-chroot`.
4. **`enable_sandbox_services.yml`** — Enable Docker & Samba in base image, start them, launch Kanban compose stack from `/mnt/ssd/ee-kanban`.
5. **`sandbox_nginx.yml`** — Install Docker, deploy Nginx container, verify HTTP response.
6. **`deploy_ee_kanban_sandbox.yml`** — Configure Samba share, create systemd web unit for Kanban HTML.

### Node Status

| Field | Value |
|---|---|
| Registered | `true` |
| Drift | `none` |
| Loaded models | none |
| Services (defined) | none (managed externally) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel to mount the real root filesystem; overlayroot hooks in here. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **SMB / Samba** | Server Message Block protocol; Samba is the Linux implementation for file sharing over a network. |
| **Nginx** | A high-performance HTTP server and reverse proxy, commonly run in lightweight containers. |
| **systemd** | The init system and service manager on modern Linux; manages unit files for services, mounts, and timers. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines over SSH. |
| **Drift** | The difference between defined (desired) state and detected (actual) state of a node. |
| **USB quirk** | A kernel flag that forces specific USB device behavior (e.g., using the `usb-storage` driver instead of UAS) for compatibility. |
| **`overlayroot-chroot`** | A helper that enters the base (read-only) filesystem image so persistent changes can be written before the overlay is applied. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:25 PM EST.*
