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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed a discovery cycle.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): The playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs via `update-initramfs -u` so the hook activates at boot. The overlay mode is parameterised — pass `-e overlay_mode=disabled` to temporarily unlock the root for maintenance.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. The mount is created at `/mnt/ssd` both in the live overlay and persisted into the base image's `/etc/fstab` via `overlayroot-chroot`, ensuring the mount survives reboots.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex guard that avoids duplication, then reboots with a 120-second timeout.

**Services in Overlay** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` alone won't persist. This playbook uses `overlayroot-chroot` to enable `docker.service` and `smbd.service` inside the base image, then starts them in the live session. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**Nginx Container** (`sandbox_nginx.yml`): Deploys `nginx:alpine` via Docker, mapping host port **8088** to container port 80. The playbook verifies the container responds with HTTP 200 before reporting success.

**EE Kanban & Samba** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and creates a systemd unit `ee-kanban-web.service` that serves static HTML from `/srv/ee-workspace/web` on port **8088** via Python's built-in HTTP server.

### Port Summary

| Port | Service | Protocol |
|---|---|---|
| 8088 | Nginx / EE Kanban web | HTTP |
| 445 | Samba (`smbd`) | SMB |

---

## Deployment & Wiring

### Execution Order

Playbooks should be applied in dependency order:

1. **`fix_sandbox_usb_quirk.yml`** — kernel-level USB fix (requires reboot)
2. **`sandbox-immutable.yml`** — establish the immutable root
3. **`setup_sandbox_ssd.yml`** — format and mount persistent storage
4. **`enable_sandbox_services.yml`** — enable Docker and Samba in the base image
5. **`sandbox_nginx.yml`** or **`deploy_ee_kanban_sandbox.yml`** — deploy workloads

### Systemd Units

| Unit | Trigger | State |
|---|---|---|
| `ee-kanban-web.service` | `deploy_ee_kanban_sandbox.yml` | enabled, restart=always |
| `docker.service` | `enable_sandbox_services.yml` | enabled via overlayroot-chroot |
| `smbd.service` | `enable_sandbox_services.yml` | enabled via overlayroot-chroot |

### Maintenance Workflow

To patch the base OS (e.g., install a new package permanently):

```bash
# 1. Disable overlay
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled

# 2. Reboot — root is now writable
ssh sandbox reboot

# 3. Apply changes (apt install, config edits, etc.)

# 4. Re-enable overlay
ansible-playbook sandbox-immutable.yml

# 5. Reboot — changes are now baked into the base image
```

### Drift & Registration

The node currently shows `registered: false` and `detected: unreachable` with drift present. Once the node comes back online and discovery runs, the `detected` roles and services arrays should populate to match the `defined` state. Until then, treat the node as **provisioned but dormant**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary filesystem — a filesystem that lives in RAM, offering fast reads/writes but no persistence across reboots. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, discarding all changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB enclosures often don't support it reliably. |
| **S

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:26 PM EST.*
