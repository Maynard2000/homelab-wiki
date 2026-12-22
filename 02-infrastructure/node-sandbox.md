# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

### Immutable Root via Overlayroot

The root filesystem runs in **tmpfs overlay mode** (`tmpfs:size=1536m`). A read-only base image sits on the SD card, and a writable RAM-backed overlay is layered on top at boot. Any writes — package installs, config edits, file creation — vanish on reboot. To update the base OS, you disable the overlay (`-e overlay_mode=disabled`), reboot, patch, then re-enable it. The `overlayroot` package installs a hook into the initramfs so the overlay is active from the earliest boot stage.

### Persistent Storage: USB SSD

Because the root is ephemeral, persistent data lives on an externally attached USB [SSD](/glossary#ssd):

| Component | Detail |
|---|---|
| Device | ASMedia `174c:55aa` |
| Filesystem | ext4, label `ee-ssd` |
| Mount point | `/mnt/ssd` |
| Mount options | `defaults,noatime,nofail` |

A USB storage quirk (`usb-storage.quirks=174c:55aa:u`) is applied via `/boot/firmware/cmdline.txt` to ensure reliable device enumeration. The `nodiscard` flag on the ext4 format avoids TRIM commands over USB.

### Roles

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Docker-based Nginx container |

### Key Services

**Samba (EE Workspace):** An authenticated share at `/srv/ee-workspace` is configured for user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. The share is browseable but not guest-accessible.

**EE Kanban Web Server:** A systemd unit (`ee-kanban-web.service`) runs a Python 3 HTTP server on **port 8088**, serving static files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Nginx Container:** A Docker container (`nginx_sandbox`) runs `nginx:alpine`, mapping host port **8088** to container port **80**. It uses `restart_policy: unless-stopped` and is verified via an HTTP 200 check after deployment.

> **Note:** Both the Kanban web server and the Nginx container target port 8088. Only one can bind at a time — choose based on workload.

### Overlay-Aware Service Management

Because the root filesystem is read-only, enabling services requires writing inside the persistent base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures `fstab` entries and systemd enablement survive reboots. The `setup_sandbox_ssd.yml` playbook uses the same technique to persist the SSD mount in `/etc/fstab`.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (Python HTTP) | 8088 | TCP |
| Nginx (Docker) | 8088→80 | TCP |
| Samba (smbd) | 445 | TCP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `network.target` |
| `docker.service` | system | enabled via overlayroot-chroot |
| `smbd.service` | system | enabled via overlayroot-chroot |

### Deployment Order

1. **`fix_sandbox_usb_quirk.yml`** — patches `cmdline.txt`, reboots (120s timeout).
2. **`sandbox-immutable.yml`** — installs overlayroot, writes config, rebuilds initramfs.
3. **`setup_sandbox_ssd.yml`** — formats SSD, mounts at `/mnt/ssd`, persists fstab entry.
4. **`enable_sandbox_services.yml`** — enables Docker and Samba inside the persistent base.
5. **`deploy_ee_kanban_sandbox.yml`** — configures Samba share and Kanban web service.
6. **`sandbox_nginx.yml`** — deploys Nginx container (alternative to Kanban web).

### Drift Remediation

Since the node is currently `unreachable`, the first step is to confirm network connectivity and SSH access. Once online, run discovery to populate `detected` roles and services, then compare against `defined` to resolve drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, enabling immutability. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded into memory during early boot to mount the real root. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol issues. |
| **Samba (smbd)** | An open-source implementation of SMB/CIFS networking, allowing file sharing with Windows, macOS, and Linux. |
| **fstab** | `/etc/fstab` — the file that defines how disk partitions are mounted at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and deploy systems over SSH. |
| **Drift** | The difference between defined (desired) state and detected (actual) state on a node. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:28 PM EST.*
