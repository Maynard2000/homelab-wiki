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
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs via `update-initramfs -u` so the overlay hook activates at boot.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. Mounts it at `/mnt/ssd` with `defaults,noatime,nofail`. Because the root is read-only, the fstab entry is persisted inside the overlay using `overlayroot-chroot` — a chroot into the overlay's writable layer to modify `/etc/fstab`.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots with a 120-second timeout.

**Service Persistence** (`enable_sandbox_services.yml`): Uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the overlay, ensuring these services start on every boot despite the read-only base.

**EE Kanban Deployment** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and deploys a systemd unit `ee-kanban-web.service` that runs `python3 -m http.server 8088` from the workspace's `web/` directory.

**Nginx Container** (`sandbox_nginx.yml`): Deploys `nginx:alpine` via Docker, mapping host port `8088` to container port `80`. Includes a health-check loop that polls the endpoint until HTTP 200 is returned.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both the Kanban web server and Nginx container bind to port 8088. Only one can be active at a time; they are mutually exclusive deployments.

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `python3 -m http.server` | `network.target` |
| `docker.service` | Docker daemon | Enabled via overlay |
| `smbd.service` | Samba daemon | Enabled via overlay |

The `ee-kanban-web.service` runs as user `maynard`, uses `Restart=always`, and is installed to `multi-user.target`.

### Playbook Execution Order

For initial provisioning, run playbooks in this sequence:

1. `fix_sandbox_usb_quirk.yml` — ensures USB SSD is reliably detected
2. `setup_sandbox_ssd.yml` — formats and mounts persistent storage
3. `sandbox-immutable.yml` — applies the immutable root overlay
4. `enable_sandbox_services.yml` — enables Docker and Samba in the overlay
5. `deploy_ee_kanban_sandbox.yml` or `sandbox_nginx.yml` — deploy web content

### Drift & Remediation

The node currently shows `drift: present` with `detected: unreachable`. Once the node comes online, a discovery pass should populate the `detected` roles and services arrays. If services fail to persist across reboots, verify that `overlayroot-chroot` was used for any `systemctl enable` calls — direct `systemctl enable` on the read-only base will not survive a reboot.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code changes. |
| **tmpfs** | Temporary file system — a filesystem that lives in RAM, offering fast reads/writes but no persistence across reboots. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, discarding all changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB bridges often don't support it reliably. |
| **SMB / Samba** | Server Message Block protocol / Samba — the Linux implementation for file and print sharing over networks. |
| **fstab** | Filesystem table — `/etc/fstab` lists filesystems to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Drift** | A divergence between defined (intended) state and detected (actual) state in the homelab inventory. |
| **Ansible** | An agentless automation tool

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:48 AM EST.*
