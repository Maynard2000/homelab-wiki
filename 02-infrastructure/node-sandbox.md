# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk + reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`. After any config change, `update-initramfs -u` rebuilds the initramfs so the overlay hook activates at boot.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. The mount is applied immediately and persisted via `overlayroot-chroot` — a chroot into the overlay's writable layer — to append the fstab entry into the base image's `/etc/fstab`.

**Service Persistence** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` alone won't survive reboots. The playbook uses `overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'` to write the symlinks into the persistent base layer.

**Kanban Web Service** (`deploy_ee_kanban_sandbox.yml`): Deploys a systemd unit `ee-kanban-web.service` running `python3 -m http.server 8088` from `/srv/ee-workspace/web`. Also configures an authenticated Samba share (`[ee-workspace]`) restricted to user `maynard`.

**Nginx Container** (`sandbox_nginx.yml`): Runs `nginx:alpine` in Docker, mapping host port `8088` to container port `80`. Includes a health-check loop that polls until HTTP 200 is returned.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| ee-kanban-web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both the Kanban web server and Nginx container bind to port 8088. Only one can be active at a time; the other must be stopped or remapped.

### Systemd Units

- **`ee-kanban-web.service`** — Python HTTP server, user `maynard`, working directory `/srv/ee-workspace/web`, `Restart=always`, `WantedBy=multi-user.target`.
- **`docker.service`** — Standard Docker daemon, enabled via overlayroot-chroot.
- **`smbd.service`** — Samba daemon, enabled via overlayroot-chroot.

### Deployment Order

1. **USB quirk** (`fix_sandbox_usb_quirk.yml`) — must run first; triggers a reboot.
2. **Immutable root** (`sandbox-immutable.yml`) — establishes the overlay.
3. **SSD setup** (`setup_sandbox_ssd.yml`) — formats and mounts persistent storage.
4. **Services** (`enable_sandbox_services.yml`) — enables Docker and Samba.
5. **Workloads** (`deploy_ee_kanban_sandbox.yml` or `sandbox_nginx.yml`) — deploys application layer.

### Drift & Remediation

Current drift (`defined: active` vs `detected: unreachable`) means the node is not responding to discovery. Bringing it back online requires physical or remote power-cycle verification, then re-running the discovery pipeline to confirm roles and services match the defined state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **SMB / Samba** | Server Message Block protocol / its open-source Linux implementation — enables file sharing over the network. |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **drift** | The difference between defined (intended) state and detected (actual) state in the homelab inventory. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote systems over SSH. |
| **Docker** | A platform for running applications in isolated containers using OS-level virtualization. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:12 AM EST.*
