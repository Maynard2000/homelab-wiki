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

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Services & Ports

| Service | Port | Unit / Method |
|---|---|---|
| Nginx (Docker) | 8088 | `nginx_sandbox` container |
| EE Kanban Web | 8088 | `ee-kanban-web.service` |
| Samba (`smbd`) | 445 | systemd, via overlayroot |
| Docker | — | systemd, via overlayroot |

The Nginx container (`nginx:alpine`) maps host port `8088` to container port `80`. The EE Kanban static web server also binds `8088` via `python3 -m http.server`, serving from `/srv/ee-workspace/web`. These two services share the same port and cannot run simultaneously — the active deployment depends on which playbook was last applied.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only, no guest access
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

### Overlayroot-Aware Service Management

Because the root filesystem is read-only, systemd unit enablement must be performed inside the overlay using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the enablement symlinks into the persistent base image rather than the ephemeral overlay, ensuring services survive reboots.

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via the `fstab` entry (persisted in the base image).
4. **Services** start: [Docker](/glossary#docker), Samba, and any enabled units.

### Key Deployment Steps

1. **Immutable root:** Run `sandbox-immutable.yml` to install `overlayroot`, write `/etc/overlayroot.conf`, and rebuild initramfs (`update-initramfs -u`).
2. **SSD setup:** Run `setup_sandbox_ssd.yml` to format `/dev/sda1` as ext4, mount to `/mnt/ssd`, and persist the `fstab` entry via `overlayroot-chroot`.
3. **USB quirk:** Run `fix_sandbox_usb_quirk.yml` to prepend the quirk string to `cmdline.txt` and reboot.
4. **Services:** Run `enable_sandbox_services.yml` to enable Docker and Samba inside the overlay, then start them.
5. **Workloads:** Deploy [Kanban](/glossary#kanban) or Nginx via their respective playbooks.

### Drift & Remediation

With `drift: present` and `detected: unreachable`, the node needs to be brought online and re-registered. Once reachable, a discovery pass should populate the `detected` roles and services fields. If the node has been rebuilt or the SD card re-imaged, re-run the full playbook suite in order (immutable → SSD → quirk → services → workloads).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **tmpfs** | Temporary file storage in RAM; data is lost on reboot or power loss. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel early in boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that informs SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the file listing filesystems to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software providing file and print sharing via the SMB/CIFS protocol, enabling Windows/Linux/macOS interoperability. |
| **Docker** | A platform for running applications in isolated containers. |
| **Nginx** | A high-performance web server and reverse proxy. |
| **drift** | The divergence between defined (desired) state and detected (actual) state in infrastructure management. |
| **Ansible playbook** | A YAML file defining ordered tasks to configure or deploy software on target hosts. |
| **overlayroot-chroot** | A command that enters the persistent base image's chroot, allowing writes that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:29 AM EST.*
