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
| `setup_sandbox_ssd.yml` | Format & persist USB SSD mount |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service Configurations

**EE Kanban Web Server** — A systemd unit (`ee-kanban-web.service`) runs a Python HTTP server on port **8088**, serving static files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Samba Share** — An authenticated share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and standard `0664`/`0775` masks.

**Nginx Container** — A Docker container (`nginx_sandbox`) runs `nginx:alpine` with host port **8088** mapped to container port 80, restart policy `unless-stopped`.

### Working Inside the Read-Only Root

Because the root is immutable, persistent system changes (fstab entries, systemd enables) must be written through `overlayroot-chroot`:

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
| Nginx Container | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `python3 -m http.server 8088` | `multi-user.target` |
| `docker.service` | Standard Docker daemon | Enabled via overlayroot-chroot |
| `smbd.service` | Samba daemon | Enabled via overlayroot-chroot |

### Deployment Sequence

1. **USB quirk** — `fix_sandbox_usb_quirk.yml` patches `cmdline.txt` and reboots.
2. **Immutable root** — `sandbox-immutable.yml` installs overlayroot, writes config, rebuilds initramfs.
3. **SSD setup** — `setup_sandbox_ssd.yml` formats `/dev/sda1`, mounts at `/mnt/ssd`, persists fstab via `overlayroot-chroot`.
4. **Services** — `enable_sandbox_services.yml` enables Docker and Samba in the base image, starts them, and launches the EE Kanban compose stack from `/mnt/ssd/ee-kanban`.
5. **Web/Kanban** — `deploy_ee_kanban_sandbox.yml` configures Samba share and the static web systemd unit.

### Drift Status

The node reports **zero drift** — all defined roles match detected state, and the node is actively reachable.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device that doesn't enumerate correctly by default. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot. |
| **SMB / Samba** | Server Message Block protocol; Samba is the Linux implementation for file sharing over a network. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines over SSH. |
| **Drift** | The difference between declared (desired) state and detected (actual) state of a node. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a single YAML file. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:21 AM EST.*
