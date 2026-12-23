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

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel quirk for ASMedia SSD |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx reverse proxy |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`. After any config change, `update-initramfs -u` rebuilds the initramfs so the overlay hook activates at boot.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and `-E nodiscard`. Mounts to `/mnt/ssd` immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot` — a chroot into the underlying read-only layer so the mount survives reboots.

**Service Persistence** (`enable_sandbox_services.yml`): Uses the same `overlayroot-chroot` technique to run `systemctl enable docker.service smbd.service` inside the base image, ensuring services auto-start after each reboot despite the ephemeral root.

**EE Kanban Deployment** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and deploys a systemd unit `ee-kanban-web.service` that runs `python3 -m http.server` on port **8088** from the workspace's `web/` subdirectory.

**Nginx Container** (`sandbox_nginx.yml`): Runs `nginx:alpine` in Docker, mapping host port **8088** to container port 80. Includes a health-check loop that polls until HTTP 200 is returned.

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both the Kanban web server and Nginx container target port 8088. Only one can bind at a time; the active service depends on which was deployed last.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the [overlayroot](/glossary#overlayroot) hook — root becomes a [tmpfs](/glossary#tmpfs) overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, and `ee-kanban-web`.

### Applying Changes

Because the root is ephemeral, any persistent change requires writing into the base image:

```bash
# Example: persist a new fstab entry
overlayroot-chroot /bin/bash -c '
  echo "LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2" >> /etc/fstab
'
```

To patch the base OS itself:

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, apply updates
ansible-playbook sandbox-immutable.yml  # re-enables overlay
```

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `python3 -m http.server 8088` | `multi-user.target` |
| `docker.service` | Docker daemon | enabled via overlayroot-chroot |
| `smbd.service` | Samba daemon | enabled via overlayroot-chroot |

### Drift & Remediation

Current drift (`defined: active` vs `detected: unreachable`) means discovery cannot confirm the node's state. Remediation requires bringing the node online and re-running discovery to reconcile defined roles and services against observed reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem; contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points for automatic mounting at boot. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **SMB / Samba** | Server Message Block protocol; Samba is the Linux implementation allowing file sharing with Windows, macOS, and Linux clients. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **chroot** | Change Root — temporarily changing the apparent root directory for a process, used here to write to the base image beneath the overlay. |
| **Drift**

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:31 PM EST.*
