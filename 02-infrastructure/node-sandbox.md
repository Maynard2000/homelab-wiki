# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

### Immutable Root via Overlayroot

The root filesystem runs in **tmpfs overlay mode** (`tmpfs:size=1536m`). A read-only base image sits on the SD card, and a writable RAM-backed overlay is layered on top at boot. Any writes — package installs, config edits, file creation — vanish on reboot. To update the base OS, you disable the overlay (`-e overlay_mode=disabled`), reboot, patch, then re-enable it. The `overlayroot` package installs a hook into the initramfs so the overlay is active from the earliest boot stage.

### Persistent Storage: USB SSD

Because the root is ephemeral, persistent data lives on an externally attached USB [SSD](#learning-corner):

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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has no active discovery agent reporting back.

---

## Configuration & Components

### Playbook Inventory

All sandbox configuration is managed through dedicated Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| `setup_sandbox_ssd.yml` | Format USB SSD, mount, persist fstab entry |
| `fix_sandbox_usb_quirk.yml` | Add kernel USB quirk to cmdline.txt, reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba inside read-only rootfs |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + static web server for Kanban |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`. After writing, it runs `update-initramfs -u` so the overlay hook activates at boot. The playbook is idempotent — initramfs is only rebuilt when the config actually changes.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. Mounts immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot` — a chroot into the underlying read-only layer so the mount survives reboots.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication. Triggers a reboot with a 120-second timeout to apply the kernel parameter.

**Service Persistence** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` alone won't persist. This playbook uses `overlayroot-chroot` to enable `docker.service` and `smbd.service` inside the base image, then starts them in the live overlay.

### Services & Ports

| Service | Port | Notes |
|---|---|---|
| Nginx (Docker) | `8088` | `nginx:alpine` container, maps host 8088 → container 80 |
| EE Kanban Web | `8088` | Python `http.server` via systemd unit `ee-kanban-web` |
| Samba (`smbd`) | 445 | Share `ee-workspace` at `/srv/ee-workspace`, user `maynard` only |
| Docker | — | Engine for containerized workloads |

> **Note:** Both Nginx and EE Kanban Web target port 8088. Only one can bind at a time; they are mutually exclusive deployments.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the [overlayroot](/glossary#overlayroot) hook — root becomes a [tmpfs](/glossary#tmpfs) overlay on the read-only SD card image.
2. **Kernel** reads `/boot/firmware/cmdline.txt`, applying the USB storage quirk for the ASMedia bridge.
3. **systemd** mounts `/mnt/ssd` from `/etc/fstab` (persisted via `overlayroot-chroot`).
4. **Services** start: [Docker](/glossary#docker), Samba, and any enabled units.

### Applying Changes

Because the root resets on every reboot, persistent changes must be written into the base image via `overlayroot-chroot`. The standard workflow for OS updates:

```
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, patch, update packages
ansible-playbook sandbox-immutable.yml   # re-enable overlay
```

### Systemd Units

The `ee-kanban-web.service` unit runs a Python HTTP server as user `maynard` from `/srv/ee-workspace/web`, with `Restart=always` for resilience. It is enabled via `daemon_reload` in the playbook handler.

### Docker Workloads

The Nginx deployment (`sandbox_nginx.yml`) ensures Docker is installed, adds user `maynard` to the `docker` group, starts the engine, and launches an `nginx:alpine` container with `restart_policy: unless-stopped`. A verification step polls `http://<host>:8088` with up to 10 retries (2-second delay) to confirm HTTP 200.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts; faster and more durable than spinning disks. |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem; contents are lost on reboot or power loss. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **fstab** | Filesystem Table (`/etc/fstab`) — lists devices and mount points the OS should mount at boot. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Samba / smbd** | Software providing file and print sharing between Linux and Windows systems using the SMB protocol. |
| **drift** | A discrepancy between the *defined* (intended) state and the *detected* (actual) state of a node. |
| **chroot** | Change Root — temporarily changing the apparent root directory for a process, used here to write to the read-only base image. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:28 PM EST.*
