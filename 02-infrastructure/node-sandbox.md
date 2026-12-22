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

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each targeting a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerised Nginx reverse proxy |

### Key Services

**Samba (smbd):** An authenticated share `[ee-workspace]` is provisioned at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. File masks are set to `0664` / `0775` for group-writable collaboration.

**EE Kanban Web:** A lightweight Python `http.server` runs as a systemd unit (`ee-kanban-web.service`) on port **8088**, serving static HTML from `/srv/ee-workspace/web`. It runs under user `maynard` with `Restart=always`.

**Nginx (Docker):** A containerised `nginx:alpine` instance (`nginx_sandbox`) maps host port **8088** to container port 80. The playbook includes a health-check loop that polls the endpoint from localhost until HTTP 200 is confirmed.

> **Note:** Both the Kanban web server and Nginx container target port 8088. Only one can bind at a time — coordinate deployments to avoid conflicts.

### Overlayroot-Aware Service Management

Because the root filesystem is read-only, standard `systemctl enable` calls fail silently or are lost on reboot. The `enable_sandbox_services.yml` playbook works around this by using `overlayroot-chroot` to write systemd symlinks into the persistent base image:

```
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures services survive reboots even though the overlay itself is ephemeral.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088→80 | HTTP |
| Samba | 445 | SMB |

### Systemd Units

- **`ee-kanban-web.service`** — Python static file server, user `maynard`, working directory `/srv/ee-workspace/web`, `Restart=always`, `WantedBy=multi-user.target`.
- **`docker.service`** — Standard Docker daemon, enabled via overlayroot-chroot.
- **`smbd.service`** — Samba daemon, enabled via overlayroot-chroot.

### Deployment Sequence

1. **Flash base image** to SD card; boot and verify network.
2. **Run `fix_sandbox_usb_quirk.yml`** — patches `cmdline.txt`, reboots.
3. **Run `sandbox-immutable.yml`** — installs overlayroot, rebuilds initramfs, reboots.
4. **Run `setup_sandbox_ssd.yml`** — formats SSD, mounts at `/mnt/ssd`, persists fstab via overlayroot-chroot.
5. **Run `enable_sandbox_services.yml`** — enables Docker and Samba in the persistent layer.
6. **Run `deploy_ee_kanban_sandbox.yml`** or **`sandbox_nginx.yml`** — deploys web services as needed.

All playbooks target `hosts: sandbox` with `become: true` (root escalation). The inventory source is `~/homelab-iac/inventory.json`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents exist only until reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection. |
| **SMB / Samba** | Server Message Block protocol / its open-source Linux implementation — enables file sharing over the network. |
| **fstab** | Filesystem table (`/etc/fstab`) — declares which devices mount where at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **drift** | A state mismatch between defined intent (YAML) and detected reality (discovery scan). |
| **overlayroot-chroot** | A helper that enters the persistent base image's chroot, allowing writes that survive reboot. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:06 AM EST.*
