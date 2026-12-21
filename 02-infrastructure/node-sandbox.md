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

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of Ansible playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel quirk for ASMedia bridge |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | Native service |
| Docker | 2375 | Native service |

> **Note:** Both the Nginx container and the EE Kanban static web server target port **8088**. They cannot run simultaneously on the same port — one must be retired or remapped if both are needed.

### Samba Share: `ee-workspace`

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share rooted at `/srv/ee-workspace`. It is restricted to user `maynard` with `force user = maynard`, writable, and not guest-accessible. The share is defined via `blockinfile` in `/etc/samba/smb.conf`.

### Docker & Container Workloads

The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to persistently enable `docker.service` and `smbd.service` inside the read-only base image. It also starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook separately deploys an `nginx:alpine` container with restart policy `unless-stopped`.

## Deployment & Wiring

### Bootstrapping Order

Deployment follows a strict sequence due to the immutable root:

1. **USB quirk** (`fix_sandbox_usb_quirk.yml`) — patches `cmdline.txt`, reboots.
2. **SSD setup** (`setup_sandbox_ssd.yml`) — formats `/dev/sda1`, mounts at `/mnt/ssd`, persists fstab entry via `overlayroot-chroot`.
3. **Immutable root** (`sandbox-immutable.yml`) — installs `overlayroot`, writes `/etc/overlayroot.conf`, rebuilds initramfs.
4. **Services** (`enable_sandbox_services.yml`) — enables Docker and Samba inside the overlay base.
5. **Workloads** (`sandbox_nginx.yml`, `deploy_ee_kanban_sandbox.yml`) — deploys containers and web services.

### Persisting Changes on an Immutable Root

Because the root resets on every reboot, any configuration that must survive requires writing into the **base image** via `overlayroot-chroot`. This command enters the read-only layer and allows modifications that persist across reboots. The SSD setup and service-enablement playbooks both rely on this pattern.

### Systemd Units

The `ee-kanban-web.service` unit runs a Python 3 HTTP server on port 8088 from `/srv/ee-workspace/web`, executing as user `maynard` with `Restart=always`. It is enabled via systemd and started by the deploy playbook's handler.

### Drift & Remediation

With `drift: present` and `detected: unreachable`, the node needs to be brought online and a discovery cycle run to reconcile defined roles against observed state. Once reachable, re-running the full playbook suite will re-establish the intended configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **tmpfs** | Temporary file system — a filesystem that lives in RAM, offering fast reads/writes but losing data on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, discarding changes at reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, common over USB where TRIM is unreliable. |
| **USB quirk** | A kernel-level workaround for hardware-specific bugs in USB device enumeration or behavior. |
| **fstab** | Filesystem table (`/etc/fstab`) — lists devices and mount points to be mounted at boot. |
| **Samba / smbd** | Samba provides file sharing over SMB/CIFS protocol (Windows-compatible). `smbd` is the daemon that serves shares. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **Drift** | The difference between the desired (defined) state and the observed (detected) state of a node. |
| **`overlayroot-chroot`** | A command that enters the persistent base image layer of an overlayroot system, allowing writes that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:24 AM EST.*
