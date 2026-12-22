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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its initial registration with the inventory system.

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Installs overlayroot, writes config, rebuilds initramfs |
| `setup_sandbox_ssd.yml` | Formats USB SSD, mounts at `/mnt/ssd`, persists fstab |
| `fix_sandbox_usb_quirk.yml` | Adds USB quirk to `cmdline.txt`, reboots |
| `enable_sandbox_services.yml` | Enables Docker & Samba inside read-only rootfs |
| `deploy_ee_kanban_sandbox.yml` | Deploys Samba share + Kanban web server |
| `sandbox_nginx.yml` | Runs Nginx in Docker on port 8088 |

### Key Services

**Samba (EE Workspace):** An authenticated Samba share is configured for user `maynard`, serving `/srv/ee-workspace` with `force user = maynard` and `create mask = 0664`. This provides LAN-accessible file storage for the EE Kanban project.

**EE Kanban Web Server:** A systemd unit (`ee-kanban-web.service`) runs a Python HTTP server on port **8088**, serving static HTML from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Nginx (Docker):** A containerized Nginx (`nginx:alpine`) also binds host port **8088** (container port 80). This appears to be an alternative or predecessor to the Kanban web server — both target the same port, so only one can be active at a time.

### Working Inside the Immutable Root

Because the root filesystem is read-only, persistent configuration changes must be written into the base image using `overlayroot-chroot`. This is used in two playbooks:

- **`setup_sandbox_ssd.yml`** — persists the `/mnt/ssd` mount point and fstab entry into the base image.
- **`enable_sandbox_services.yml`** — enables `docker.service` and `smbd.service` inside the base image so they start automatically on each boot.

Without this step, [systemd](/glossary#systemd) enablement would be lost on every reboot.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |
| Samba | 445 | SMB |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `python3 -m http.server 8088` | `multi-user.target` |
| `docker.service` | Docker daemon | Enabled via overlayroot-chroot |
| `smbd.service` | Samba daemon | Enabled via overlayroot-chroot |

### Deployment Order

The playbooks are designed to run in sequence:

1. **`fix_sandbox_usb_quirk.yml`** — apply USB quirk, reboot for reliable SSD detection.
2. **`sandbox-immutable.yml`** — install overlayroot, configure tmpfs overlay, rebuild initramfs.
3. **`setup_sandbox_ssd.yml`** — format and mount the USB SSD, persist fstab in base image.
4. **`enable_sandbox_services.yml`** — enable Docker and Samba in the base image, start them, launch Kanban containers.
5. **`deploy_ee_kanban_sandbox.yml`** — configure Samba share and deploy the Kanban web service.

### Drift & Remediation

The current `drift: present` status means the defined state (active, with roles) does not match the detected state (unreachable, no roles). To resolve drift, the node must be brought online and the playbooks re-run to confirm service registration. The `registered: false` flag suggests the node has not yet been added to the active inventory or has fallen out of discovery scope.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code changes. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents are lost on reboot. Used here as the writable overlay layer. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the system immutable by default. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot, before the real root is mounted. The overlayroot hook lives here. |
| **ext4** | Fourth extended filesystem — a standard Linux journaling filesystem used on the USB SSD. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB-attached SSDs may not support it reliably. |
| **USB quirk** | A kernel flag that forces specific USB device behavior — here, the `u` flag tells the kernel to use the `usb-storage` driver instead of UAS for the ASMedia bridge. |
| **SMB / Samba** | Server Message Block protocol / Samba — the protocol and software for file sharing over a network. |
| **fstab** | Filesystem table (`/etc/fstab`) — a configuration file listing devices and mount points to be mounted at boot. |
| **systemd** | The init system and service manager for modern Linux — handles boot, service lifecycle, and dependencies. |
| **Drift** | A mismatch between the defined (desired) state and the detected (actual) state of a node. |
| **Ansible playbook** | A YAML file defining a sequence of automation tasks to run on target hosts. |
| **overlayroot-chroot** | A command that enters a chroot of the *base* (read-only) image, allowing persistent changes to survive re

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:49 AM EST.*
