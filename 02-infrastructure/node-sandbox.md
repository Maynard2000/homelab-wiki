# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](/glossary#ci-cd) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Key Services & Ports

| Service | Port | Type |
|---|---|---|
| `ee-kanban-web` | 8088 | systemd (Python HTTP) |
| Nginx (`nginx_sandbox`) | 8088→80 | Docker container |
| Samba (`smbd`) | 445 | systemd |
| Docker | — | systemd |

> **Note:** Both `ee-kanban-web` and the Nginx container target port **8088**. Only one can bind at a time; the other must be stopped or remapped before starting the second.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. The share is browsable but not guest-accessible.

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts Docker and launches an `ee-kanban` compose stack from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook separately deploys an `nginx:alpine` container with a health-check loop that polls port 8088 until it returns HTTP 200.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `/boot/firmware/cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service`, `smbd.service`, and `ee-kanban-web.service`.

### Persisting Changes Across Reboots

Because the root is ephemeral, any configuration that must survive a reboot has to be written into the **base image** using `overlayroot-chroot`. The `setup_sandbox_ssd.yml` playbook demonstrates this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  mkdir -p /mnt/ssd
  grep -q "LABEL=ee-ssd" /etc/fstab || \
  echo "LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2" >> /etc/fstab
'
```

The same technique is used in `enable_sandbox_services.yml` to enable `docker` and `smbd` at boot inside the read-only rootfs.

### Applying the USB Quirk

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then triggers a reboot with a 120-second timeout.

### Updating the Base OS

To patch the immutable base image:

1. Run `sandbox-immutable.yml` with `-e overlay_mode=disabled`.
2. Reboot — the root is now writable.
3. Apply updates, install packages, modify configs.
4. Re-run `sandbox-immutable.yml` (default `overlay_mode=tmpfs:size=1536m`) and reboot to re-enable immutability.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB-attached SSDs may not support it reliably. |
| **USB quirk** | A kernel-level workaround for hardware that doesn't enumerate or behave correctly with default drivers. |
| **SMB / Samba** | Server Message Block protocol / Samba — the Linux implementation for file and print sharing over a network. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Ansible playbook** | A YAML file defining a set of tasks to automate configuration on remote hosts. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a single YAML file. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:16 PM EST.*
