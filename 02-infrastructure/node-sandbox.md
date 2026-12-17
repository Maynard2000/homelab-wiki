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

**EE Kanban Web Server** (`deploy_ee_kanban_sandbox.yml`): A systemd unit (`ee-kanban-web.service`) runs a Python 3 HTTP server on **port 8088**, serving static files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Samba Share** (`deploy_ee_kanban_sandbox.yml`): An authenticated share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

**Nginx Container** (`sandbox_nginx.yml`): An `nginx:alpine` Docker container named `nginx_sandbox` maps host port **8088** to container port 80, with `restart_policy: unless-stopped`. The playbook verifies HTTP 200 response before completing.

**Docker & Samba Persistence** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` is executed inside `overlayroot-chroot` to write unit symlinks into the persistent base image. Services are then started immediately in the live overlay.

### Overlayroot Configuration

The file `/etc/overlayroot.conf` is managed by `sandbox-immutable.yml`:

```
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After any change, `update-initramfs -u` rebuilds the initramfs so the overlay hook activates at boot.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both the Kanban web server and Nginx container bind to port 8088. Only one can be active at a time; they serve different purposes and should not run simultaneously.

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `network.target` |
| `docker.service` | system | enabled via overlayroot-chroot |
| `smbd.service` | system | enabled via overlayroot-chroot |

### Recommended Deployment Order

1. **`fix_sandbox_usb_quirk.yml`** — Apply kernel quirk, reboot to ensure SSD enumerates reliably.
2. **`sandbox-immutable.yml`** — Install overlayroot, configure tmpfs mode, rebuild initramfs.
3. **`setup_sandbox_ssd.yml`** — Format SSD, mount at `/mnt/ssd`, persist fstab entry via `overlayroot-chroot`.
4. **`enable_sandbox_services.yml`** — Enable Docker and Samba in the base image, start them live.
5. **`deploy_ee_kanban_sandbox.yml`** or **`sandbox_nginx.yml`** — Deploy whichever web service is needed.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports:

- **Defined:** active
- **Detected:** active
- **Drift:** none

No services are formally registered in the node profile (`services.defined: []`), meaning service state is managed entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed before the real root filesystem mounts. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which blocks are no longer in use so it can internally clean them. `nodiscard` disables this, often needed over USB bridges that don't support it. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device that doesn't enumerate or behave correctly with default drivers. |
| **SMB / smbd** | Server Message Block — a network file-sharing protocol. `smbd` is the daemon that serves SMB shares on Linux. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Manages unit files for services, mounts, and timers. |
| **Ansible playbook** | A YAML file defining a sequence of automation tasks to run on target hosts. |
| **overlayroot-chroot** | A command that enters a chroot environment of the *persistent base image* (not the live overlay), allowing writes that survive reboot. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual observed state). Zero drift means the node matches its declared intent. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:51 AM EST.*
