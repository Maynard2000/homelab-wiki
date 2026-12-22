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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its registration handshake with the inventory system.

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web service |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Immutable Root Configuration

The `sandbox-immutable.yml` playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with the tmpfs overlay directive, and rebuilds the initramfs (`update-initramfs -u`) so the hook fires at boot. The config file is self-documenting — it includes a comment explaining the disable-patch-re-enable workflow.

### SSD Setup & Persistence

The `setup_sandbox_ssd.yml` playbook formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` extension flag. It creates `/mnt/ssd` in the active overlay, mounts immediately, then uses `overlayroot-chroot` to write the fstab entry into the **base image** so the mount survives reboots. This two-step approach — mount live, persist via chroot — is the standard pattern for any configuration that must outlive the ephemeral root.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then triggers a reboot with a 120-second timeout. This forces the kernel to use the `u` (unbound) driver path for the ASMedia bridge, resolving enumeration failures.

### Services & Workloads

**Docker and Samba** are enabled inside the overlay via `overlayroot-chroot` (so `systemctl enable` writes to the base image's systemd symlinks), then started immediately. The `enable_sandbox_services.yml` playbook also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**EE Kanban Web** is deployed via `deploy_ee_kanban_sandbox.yml`, which configures an authenticated Samba share (`[ee-workspace]`, user `maynard`, path `/srv/ee-workspace`) and creates a systemd unit `ee-kanban-web.service` running `python3 -m http.server` on port **8088**.

**Nginx** is deployed via `sandbox_nginx.yml` as a Docker container (`nginx:alpine`) mapping host port **8088** to container port 80, with a post-deploy HTTP health check (10 retries, 2-second delay).

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| ee-kanban-web | 8088 | HTTP |
| nginx_sandbox | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both ee-kanban-web and nginx_sandbox target port 8088. Only one can bind at a time; the other must be stopped or remapped.

## Deployment & Wiring

### Execution Order

Playbooks should be applied in dependency order:

1. **`fix_sandbox_usb_quirk.yml`** — kernel-level, requires reboot
2. **`sandbox-immutable.yml`** — establishes the overlay root
3. **`setup_sandbox_ssd.yml`** — formats and mounts persistent storage
4. **`enable_sandbox_services.yml`** — enables Docker/Samba in base image
5. **`deploy_ee_kanban_sandbox.yml`** or **`sandbox_nginx.yml`** — workloads

### Systemd Units

| Unit | Trigger | Runs As |
|---|---|---|
| `ee-kanban-web.service` | `multi-user.target` | `maynard` |
| `docker.service` | enabled via overlayroot-chroot | root |
| `smbd.service` | enabled via overlayroot-chroot | root |

The `ee-kanban-web.service` uses `Restart=always` for resilience. Docker and Samba are standard distribution units enabled at the base-image level.

### Key Operational Patterns

- **`overlayroot-chroot`** is the critical escape hatch: any `systemctl enable` or fstab write that must persist across reboots must be executed inside the chroot, not in the live overlay.
- **Health checks** are built into the Nginx playbook via `ansible.builtin.uri` with retry logic, ensuring the container is actually serving before the play completes.
- **Drift detection** in the node YAML compares `defined` roles/services against `detected` state. Currently, the sandbox shows drift because it is unreachable — discovery has not confirmed any of the defined configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | Filesystem table (`/etc/fstab`) — lists devices and mount points to be

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:43 AM EST.*
