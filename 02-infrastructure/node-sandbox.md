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
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`. The Kanban web server runs as a static file server from `/srv/ee-workspace/web` via a dedicated systemd unit (`ee-kanban-web.service`) with `Restart=always`.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent configuration changes must be written into the **base image** using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This enters the underlying read-only rootfs and enables services so they survive reboots. The same technique is used in `setup_sandbox_ssd.yml` to persist the `/etc/fstab` entry for the USB SSD.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** mounts `/mnt/ssd` via the `LABEL=ee-ssd` fstab entry (persisted in the base image).
4. **Services** start: Docker, Samba, and `ee-kanban-web` are enabled in the base image and come up automatically.

### Key Deployment Commands

| Action | Command |
|---|---|
| Apply immutable root | `ansible-playbook sandbox-immutable.yml` |
| Patch base OS | `-e overlay_mode=disabled`, reboot, patch, re-enable |
| Format SSD | `ansible-playbook setup_sandbox_ssd.yml` |
| Fix USB quirk | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Enable services | `ansible-playbook enable_sandbox_services.yml` |
| Deploy Nginx | `ansible-playbook sandbox_nginx.yml` |
| Deploy Kanban | `ansible-playbook deploy_ee_kanban_sandbox.yml` |

### Docker & Container Workloads

Docker is installed via `docker.io` and the user `maynard` is added to the `docker` group. The Nginx container (`nginx_sandbox`) runs `nginx:alpine` with port mapping `8088:80` and restart policy `unless-stopped`. The `enable_sandbox_services.yml` playbook also brings up a Docker Compose stack from `/mnt/ssd/ee-kanban` for the Kanban application.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles are detected, status is `active`, and no services are defined in the profile (services are managed entirely through playbooks rather than the profile's service registry).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the base OS immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **SSD** | Solid-State Drive — persistent flash-based storage. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB enclosures often don't support it reliably. |
| **fstab** | `/etc/fstab` — the system file that defines how disk partitions are mounted at boot. |
| **systemd** | The init system and service manager used by modern Linux distributions. |
| **Samba / smbd** | Software that provides file sharing over SMB/CIFS protocol, allowing Linux machines to share files with Windows, macOS, and other Linux hosts. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Drift** | The difference between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means the system matches its configuration exactly. |
| **Ansible playbook** | A YAML file containing a list of tasks and configurations to apply to target hosts. |
| **overlayroot-chroot** | A command that enters the underlying read-only base filesystem from within the overlay environment, allowing persistent changes to survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:07 AM EST.*
