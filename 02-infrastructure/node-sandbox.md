# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI/CD environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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

The node carries three defined roles, all confirmed as detected with **zero drift**:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

---

## Configuration & Components

### Playbook Inventory

All sandbox configuration is managed through Ansible playbooks in `~/homelab-iac`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format USB SSD, mount & persist fstab |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to `cmdline.txt` |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service Configurations

**EE Kanban Web Server** — A systemd unit (`ee-kanban-web.service`) runs a Python HTTP server on **port 8088**, serving static files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Samba Share** — An authenticated share `[ee-workspace]` is configured in `/etc/samba/smb.conf`, pointing to `/srv/ee-workspace`. Access is restricted to user `maynard` with `force user = maynard`, masks `0664`/`0775`.

**Nginx Container** — A Docker container (`nginx_sandbox`) runs `nginx:alpine`, mapping host port **8088** to container port **80**. The playbook includes a health-check loop that polls until HTTP 200 is returned.

### Overlayroot-Chroot Pattern

Because the root filesystem is read-only, enabling services or editing persistent config requires the `overlayroot-chroot` wrapper. The `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` playbooks both use this pattern:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes into the base image layer so changes survive reboots.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

| Unit | Trigger | Action |
|---|---|---|
| `ee-kanban-web.service` | `network.target` | Python HTTP on 8088 |
| `docker.service` | boot | Container runtime |
| `smbd.service` | boot | Samba file sharing |

### Deployment Order

1. **`fix_sandbox_usb_quirk.yml`** — Patches `cmdline.txt`, reboots to apply USB quirk.
2. **`sandbox-immutable.yml`** — Installs overlayroot, writes config, rebuilds initramfs.
3. **`setup_sandbox_ssd.yml`** — Formats SSD, mounts to `/mnt/ssd`, persists fstab via `overlayroot-chroot`.
4. **`enable_sandbox_services.yml`** — Enables Docker and Samba inside the base image, starts them, launches `ee-kanban` via `docker compose up -d` from `/mnt/ssd/ee-kanban`.
5. **`sandbox_nginx.yml`** — Ensures Docker, deploys Nginx container, verifies HTTP 200.
6. **`deploy_ee_kanban_sandbox.yml`** — Configures Samba share and Kanban web systemd unit.

### Node Status

| Field | Value |
|---|---|
| Registered | `true` |
| Drift | `none` |
| Loaded models | none |
| Status | active |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automating software testing and release pipelines. |
| **SMB** | Server Message Block — a network file-sharing protocol used by Samba. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | File System Table — a Linux config file (`/etc/fstab`) listing devices to mount at boot. |
| **initramfs** | Initial RAM Filesystem — a temporary root filesystem loaded into memory during early boot, before the real root is mounted. |
| **tmpfs** | Temporary Filesystem — a filesystem that lives in RAM; contents are lost on reboot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable config files rather than manual setup. |
| **drift** | The difference between declared intent (defined state) and observed reality (detected state) on a node. |
| **overlayroot** | A Debian/Ubuntu package that mounts a read-only base root with a writable overlay, discarding changes on reboot. |
| **overlayroot-chroot** | A command that enters the base (persistent) filesystem layer so edits survive reboots despite the overlay. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard passthrough — useful over USB where TRIM is unreliable. |
| **nofail** | A mount option that prevents boot failure if the device is absent. |
| **noatime** | A mount option that skips updating file access timestamps, reducing writes. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:15 AM EST.*
