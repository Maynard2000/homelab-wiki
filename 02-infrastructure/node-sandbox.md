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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its initial registration cycle.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`. After any config change, `update-initramfs -u` rebuilds the initramfs so the overlay hook activates at boot.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. Mounts to `/mnt/ssd` with `defaults,noatime,nofail`. Because the root is read-only, the fstab entry is persisted inside the base image using `overlayroot-chroot`.

**Service Persistence** (`enable_sandbox_services.yml`): Since `systemctl enable` writes to the (ephemeral) root, services like Docker and Samba must be enabled inside the base image via `overlayroot-chroot /bin/bash -c 'systemctl enable ...'`. The playbook then starts them immediately in the live overlay.

**EE Kanban Deployment** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and deploys a static web server via systemd unit `ee-kanban-web.service` serving from `/srv/ee-workspace/web` on port **8088**.

**Nginx Container** (`sandbox_nginx.yml`): Runs `nginx:alpine` in Docker with port mapping `8088:80`, restart policy `unless-stopped`. Includes a health-check loop that polls `http://<host>:8088` until HTTP 200 is returned.

---

## Deployment & Wiring

### Port Map

| Service | Port | Protocol |
|---|---|---|
| EE Kanban web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both the Kanban web server and Nginx container bind to port 8088. Only one can be active at a time; they are mutually exclusive deployments.

### Systemd Units

| Unit | Description |
|---|---|
| `ee-kanban-web.service` | Python3 HTTP server on 8088 |
| `docker.service` | Container runtime |
| `smbd.service` | Samba file server |

### Deployment Order

1. **USB quirk** — `fix_sandbox_usb_quirk.yml` patches `cmdline.txt` and reboots.
2. **Immutable root** — `sandbox-immutable.yml` installs overlayroot and rebuilds initramfs.
3. **SSD mount** — `setup_sandbox_ssd.yml` formats and mounts the USB SSD, persists fstab via `overlayroot-chroot`.
4. **Services** — `enable_sandbox_services.yml` enables Docker and Samba in the base image, starts them live.
5. **Workloads** — Deploy [Kanban](/glossary#kanban) or Nginx as needed.

### Drift & Remediation

The current `drift: present` status means the defined state (roles, services) does not match what discovery observes. Likely causes: the node is powered off, network-unreachable, or has not yet been registered in the inventory. Running the full playbook suite in order should reconcile the drift once the node is online.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (contents lost on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB enclosures often don't support it reliably. |
| **SMB / Samba** | Server Message Block — a network file-sharing protocol. Samba is the open-source Linux implementation. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **fstab** | `/etc/fstab` — a configuration file listing filesystems to mount at boot. |
| **drift** | A state-management concept: the difference between the *defined* (desired) configuration and the *detected* (actual) state of a node. |
| **Docker** | A platform for running applications in isolated containers using OS-level virtualization. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:07 AM EST.*
