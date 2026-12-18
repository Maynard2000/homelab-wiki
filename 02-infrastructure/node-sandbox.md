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
| `setup_sandbox_ssd.yml` | Format, mount & persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service Configurations

**EE Kanban Web Server** (`deploy_ee_kanban_sandbox.yml`) deploys a static Python HTTP server on port **8088**, serving from `/srv/ee-workspace/web`. It runs as user `maynard` under a dedicated systemd unit (`ee-kanban-web.service`) with `Restart=always`.

**Samba Share** configures an authenticated `[ee-workspace]` share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`.

**Nginx Container** (`sandbox_nginx.yml`) runs `nginx:alpine` via Docker, mapping host port **8088** to container port **80**. The playbook includes a health-check loop that polls until HTTP 200 is returned.

### Overlayroot-Chroot Pattern

Because the root filesystem is read-only, enabling services requires writing into the persistent base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` playbooks both use this pattern:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This ensures systemd unit symlinks and fstab entries survive reboots by modifying the underlying read-only image rather than the ephemeral overlay.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

| Unit | Description |
|---|---|
| `ee-kanban-web.service` | Python3 static file server |
| `docker.service` | Container runtime |
| `smbd.service` | Samba file sharing |

### Deployment Order

1. **`fix_sandbox_usb_quirk.yml`** — Apply kernel USB quirk, reboot to ensure SSD is reliably detected.
2. **`sandbox-immutable.yml`** — Install overlayroot, configure tmpfs mode, rebuild initramfs, reboot.
3. **`setup_sandbox_ssd.yml`** — Format SSD, mount at `/mnt/ssd`, persist fstab via overlayroot-chroot.
4. **`enable_sandbox_services.yml`** — Enable Docker and Samba in the persistent base image, start them, launch `ee-kanban` compose stack from `/mnt/ssd/ee-kanban`.
5. **`sandbox_nginx.yml`** — Deploy Nginx container with health verification.
6. **`deploy_ee_kanban_sandbox.yml`** — Configure Samba share and systemd web service for Kanban.

### Drift Status

The node YAML reports **zero drift** — all defined roles match detected state, status is `active`, and no loaded models are present. The node is fully converged.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that mounts the real root. Overlayroot hooks in here. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SMB / Samba** | Server Message Block protocol; Samba is the Linux implementation allowing file sharing with Windows, macOS, and Linux clients. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB enclosures often don't support it reliably. |
| **fstab** | `/etc/fstab` — the system file that defines how disk partitions are mounted at boot. |
| **systemd unit** | A configuration file that tells systemd how to start, stop, and manage a service or process. |
| **drift** | The difference between defined (desired) state and detected (actual) state in infrastructure. Zero drift means perfect convergence. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files (here, Ansible playbooks). |
| **overlayroot-chroot** | A command that enters the persistent base image's root filesystem, allowing modifications that survive reboots despite the active overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:13 PM EST.*
