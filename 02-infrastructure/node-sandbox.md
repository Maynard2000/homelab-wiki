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
| `setup_sandbox_ssd.yml` | Format USB SSD, persist fstab |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk, reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service Configurations

**EE Kanban Web Server** — A systemd unit (`ee-kanban-web.service`) runs a Python 3 HTTP server on **port 8088**, serving static HTML from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Samba Share** — An authenticated share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`.

**Nginx Container** — A Docker container (`nginx_sandbox`) runs `nginx:alpine` with host port **8088** mapped to container port 80, restart policy `unless-stopped`.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent system changes (fstab entries, systemd enables) must be written into the **base image** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This chroots into the underlying read-only base and modifies it directly, surviving the next reboot.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `multi-user.target` |
| `docker.service` | system | enabled via overlayroot-chroot |
| `smbd.service` | system | enabled via overlayroot-chroot |

### Playbook Execution Order

The correct provisioning sequence for a fresh sandbox is:

1. **`fix_sandbox_usb_quirk.yml`** — Patch `cmdline.txt`, reboot to apply USB quirk.
2. **`setup_sandbox_ssd.yml`** — Format SSD, mount at `/mnt/ssd`, persist fstab in base image.
3. **`sandbox-immutable.yml`** — Install overlayroot, configure tmpfs mode, rebuild initramfs.
4. **`enable_sandbox_services.yml`** — Enable Docker & Samba via `overlayroot-chroot`, start `ee-kanban` compose stack from `/mnt/ssd/ee-kanban`.
5. **`sandbox_nginx.yml`** — Deploy Nginx container, verify HTTP 200 on port 8088.
6. **`deploy_ee_kanban_sandbox.yml`** — Configure Samba share and Kanban web systemd unit.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node YAML's service list, indicating workloads are managed ad-hoc via playbooks rather than persistent service declarations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that prepares the real root filesystem (including activating overlayroot). |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, common over USB where TRIM may be unreliable. |
| **USB quirk** | A kernel flag that forces specific USB device behavior (here, `u` = ignore UAS driver, use standard USB mass storage for reliability). |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **SMB / smbd** | Server Message Block — a network file-sharing protocol. `smbd` is the daemon that serves SMB shares on Linux. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |
| **drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift means the system matches its configuration exactly. |
| **chroot** | Change root — temporarily alter the apparent root directory for a process, here used to modify the base image beneath the overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:15 PM EST.*
