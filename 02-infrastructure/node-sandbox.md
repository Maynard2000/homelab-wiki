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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088→80 | Docker container |
| EE Kanban web | 8088 | systemd + Python HTTP |
| Samba (`smbd`) | — | Native service |
| Docker | — | Native service |

> **Note:** Both Nginx and EE Kanban web target port **8088** — they cannot run simultaneously without a port conflict.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (no guest access)
- **Permissions:** `0664` file / `0775` directory masks

### Docker & Samba Persistence

Because the root is read-only, enabling services requires writing into the **base image** via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this technique to run `systemctl enable docker.service smbd.service` inside the persistent layer, then starts them in the live overlay.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on read-only base
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`
3. **fstab** (persisted via `overlayroot-chroot`) mounts `LABEL=ee-ssd` at `/mnt/ssd`
4. **systemd** starts enabled services (Docker, smbd)

### Key Deployment Steps

**Immutable root setup** (`sandbox-immutable.yml`):
- Installs `overlayroot` package
- Writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`
- Runs `update-initramfs -u` to activate the hook

**SSD provisioning** (`setup_sandbox_ssd.yml`):
- Formats `/dev/sda1` as ext4 with `-L ee-ssd -E nodiscard`
- Mounts immediately and persists fstab entry via `overlayroot-chroot`

**USB quirk** (`fix_sandbox_usb_quirk.yml`):
- Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt`
- Reboots to apply

**Nginx container** (`sandbox_nginx.yml`):
- Installs `docker.io`, adds `maynard` to docker group
- Runs `nginx:alpine` with port mapping `8088:80`
- Verifies HTTP 200 response with retry loop

**EE Kanban web** (`deploy_ee_kanban_sandbox.yml`):
- Creates systemd unit `ee-kanban-web.service`
- Runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`
- Configures Samba share and restarts `smbd`

### Operational Notes

- **No services are formally registered** in `profile_infra.yaml` (`services.defined: []`), meaning discovery does not track sandbox workloads.
- **Drift status:** `none` — all defined roles match detected reality.
- **Reboot discipline:** Any configuration not persisted via `overlayroot-chroot` into the base image will be lost on reboot. Always use the chroot pattern for fstab entries, systemd enables, and package installs that must survive.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem; data is lost on reboot |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol issues |
| **fstab** | Filesystem table — `/etc/fstab` lists mounts applied at boot |
| **systemd** | The init system and service manager used by most modern Linux distributions |
| **Samba / smbd** | Software providing file-sharing services (SMB/CIFS protocol) on Linux; `smbd` is the daemon |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols |
| **Docker** | A platform for running applications in isolated containers |
| **Nginx** | A high-performance web server and reverse proxy |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure systems over SSH |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node |
| **overlayroot-chroot** | A command that enters the persistent base image's root filesystem, allowing writes that survive reboot |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:21 AM EST.*
