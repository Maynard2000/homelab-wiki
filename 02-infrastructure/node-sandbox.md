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

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Installs overlayroot, writes config, rebuilds initramfs |
| `setup_sandbox_ssd.yml` | Formats USB SSD, mounts at `/mnt/ssd`, persists fstab |
| `fix_sandbox_usb_quirk.yml` | Adds USB quirk to `cmdline.txt`, reboots |
| `enable_sandbox_services.yml` | Enables Docker & Samba inside read-only rootfs |
| `sandbox_nginx.yml` | Deploys Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + static web server for Kanban |

### Key Design Decisions

**Overlayroot-chroot for persistence.** Because the root filesystem is read-only, systemd unit enables and fstab entries must be written *inside* the persistent base image using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern — it shells into `overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'` to bake service enables into the base image so they survive reboots.

**USB quirk enforcement.** The ASMedia bridge chip (`174c:55aa`) requires the `u` (unusual) quirk flag to enumerate reliably. The `fix_sandbox_usb_quirk.yml` playbook prepends this to the kernel command line and triggers a reboot with a 120-second timeout.

**Docker-based workloads.** Nginx runs as a container (`nginx:alpine`) with port mapping `8088:80`. The user `maynard` is added to the `docker` group. The container uses `restart_policy: unless-stopped` for resilience.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (Docker) | 8088 | Container |
| EE Kanban Web | 8088 | systemd (Python http.server) |
| Samba (`smbd`) | 445 | Native |
| Docker | — | Native |

> **Note:** Both Nginx and EE Kanban Web target port 8088. Only one can bind at a time; the active service depends on which was deployed last.

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** activates [overlayroot](/glossary#overlayroot) hook — [RAM](/glossary#ram) overlay layered on read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (`LABEL=ee-ssd`).
4. **Enabled services** start: `docker`, `smbd`, and any overlay-baked units.

### Applying Changes

To modify the base OS (e.g., add a new service permanently):

```bash
# 1. Disable overlay
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled

# 2. Reboot, make changes (install packages, enable services)
# 3. Re-enable overlay
ansible-playbook sandbox-immutable.yml -e overlay_mode=tmpfs:size=1536m
```

### Samba Share Configuration

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`:

- **Share name:** `ee-workspace`
- **Access:** user `maynard` only (guest access denied)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`
- **Force user:** `maynard`

### Systemd Units

The EE Kanban web server runs as `ee-kanban-web.service`:

- **User:** `maynard`
- **Working directory:** `/srv/ee-workspace/web`
- **ExecStart:** `/usr/bin/python3 -m http.server 8088`
- **Restart policy:** `always`
- **Wanted by:** `multi-user.target`

### Drift & Remediation

Current drift (`defined: active` vs `detected: unreachable`) means discovery cannot confirm the node's state. Bringing it online and re-running discovery will populate `detected` roles and services, clearing drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents exist only until reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that forces special handling for a USB device that doesn't conform to standard protocols. |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software providing file and print services over SMB/CIFS protocol, enabling Windows-compatible network shares. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |
| **Nginx** | A high-performance web server and reverse proxy, commonly used to serve static content or proxy applications. |
| **Drift** | The difference between defined (desired) state and detected (actual) state in infrastructure management. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:06 AM EST.*
