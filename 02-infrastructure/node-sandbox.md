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

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx reverse proxy |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): The playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs via `update-initramfs -u` so the overlay hook activates at boot. The overlay mode is parameterized — pass `-e overlay_mode=disabled` to temporarily disable it for maintenance.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. The mount is applied immediately and persisted into the base image's `/etc/fstab` using `overlayroot-chroot` — a critical step since direct writes to the read-only base are impossible.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex guard that prevents duplication, then reboots to apply.

**Service Persistence** (`enable_sandbox_services.yml`): Because the root is read-only, enabling services requires `overlayroot-chroot` to run `systemctl enable` inside the base image. Docker and Samba are enabled this way, then started in the live overlay.

### Deployed Services

**EE Kanban** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and deploys a systemd static web server (`ee-kanban-web.service`) serving Kanban HTML on port **8088** via Python's built-in `http.server`.

**Nginx Container** (`sandbox_nginx.yml`): Runs `nginx:alpine` in Docker, mapping host port **8088** to container port 80. The user `maynard` is added to the `docker` group. A post-deploy health check polls the endpoint until HTTP 200 is confirmed.

> **Note:** Both the Kanban web server and Nginx container target port 8088. Only one can bind at a time — coordinate deployments to avoid conflicts.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (systemd) | 8088 | HTTP |
| Nginx (Docker) | 8088→80 | HTTP |

### Systemd Units

- **`ee-kanban-web.service`** — runs as user `maynard`, working directory `/srv/ee-workspace/web`, executes `python3 -m http.server 8088`, restart policy `always`, enabled at `multi-user.target`.

### Deployment Sequence

1. **Flash base image** to SD card with Debian.
2. **Run `fix_sandbox_usb_quirk.yml`** — applies kernel quirk, reboots.
3. **Run `setup_sandbox_ssd.yml`** — formats and mounts USB SSD, persists fstab via `overlayroot-chroot`.
4. **Run `sandbox-immutable.yml`** — installs overlayroot, rebuilds initramfs, reboots.
5. **Run `enable_sandbox_services.yml`** — enables Docker and Samba in the base image, starts them live.
6. **Run `deploy_ee_kanban_sandbox.yml`** or **`sandbox_nginx.yml`** — deploys web services as needed.

### Maintenance

To patch the base OS:

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, apply updates, then re-enable:
ansible-playbook sandbox-immutable.yml
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **Samba (smbd)** | A free reimplementation of SMB/CIFS protocols, allowing Linux to share files with Windows and other systems. |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **drift** | A divergence between defined (intended) state and detected (actual) state in infrastructure management. |
| **overlayroot-chroot** | A utility that enters a chroot of the underlying read-only base image, allowing persistent configuration changes. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:08 AM EST.*
