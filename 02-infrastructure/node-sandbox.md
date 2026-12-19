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

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | Native, auth-required |
| Docker | — | Native |

> **Note:** Both Nginx and EE Kanban web bind to port 8088 — only one can run at a time.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. Guest access is disabled.

### Docker Workloads

The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to persistently enable Docker and Samba inside the read-only rootfs, then starts an `ee-kanban` compose stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook → tmpfs overlay mounted over SD card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (persisted inside the overlay base).
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Steps

**Immutable root setup** (`sandbox-immutable.yml`):
- Installs `overlayroot` package via apt.
- Writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`.
- Runs `update-initramfs -u` to activate the hook.

**SSD persistence** (`setup_sandbox_ssd.yml`):
- Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`.
- Mounts to `/mnt/ssd` immediately.
- Persists the fstab entry inside the overlay base via `overlayroot-chroot`.

**USB quirk** (`fix_sandbox_usb_quirk.yml`):
- Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt`.
- Reboots with a 120-second timeout to apply.

**Service enablement** (`enable_sandbox_services.yml`):
- Uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent base image.
- Starts both services immediately.
- Launches `docker compose up -d` from `/mnt/ssd/ee-kanban`.

### Drift Status

The node reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the base OS immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally clean them. Disabled here (`nodiscard`) because USB-connected SSDs may not support it reliably. |
| **USB quirk** | A kernel flag that forces specific behavior for a particular USB device (identified by vendor:product ID) to work around enumeration or compatibility issues. |
| **fstab** | `/etc/fstab` — the Linux file that declares which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux machines share files over SMB/CIFS protocol (the protocol Windows uses for file sharing). `smbd` is the daemon process. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Ansible playbook** | A YAML file containing a list of tasks that Ansible executes on target hosts to configure or deploy software. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means perfect alignment. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **`overlayroot-chroot`** | A command that lets you enter and modify the persistent base image underneath the active overlay — necessary for making changes that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:59 PM EST.*
