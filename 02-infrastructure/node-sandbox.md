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

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, then rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, mounts it at `/mnt/ssd`, then uses `overlayroot-chroot` to persist the fstab entry inside the read-only base image so the mount survives reboots.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and reboots. This forces the ASMedia bridge into UAS-less mode for stable enumeration.

**Service Persistence** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` alone won't persist. The playbook uses `overlayroot-chroot` to enable `docker.service` and `smbd.service` inside the base image, then starts them in the live overlay.

### Services & Ports

| Service | Port | Notes |
|---|---|---|
| Nginx (Docker) | `8088` | `nginx:alpine` container |
| EE Kanban Web | `8088` | Python `http.server` |
| Samba (`smbd`) | 445 | Share: `ee-workspace` |
| Docker | — | Container runtime |

> **Note:** Both Nginx and EE Kanban web target port 8088 — only one should run at a time.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, create mask `0664`, and directory mask `0775`.

---

## Deployment & Wiring

### Execution Order

Playbooks must be applied in sequence on first provisioning:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `setup_sandbox_ssd.yml` — format, mount, persist fstab
3. `sandbox-immutable.yml` — enable overlayroot + reboot
4. `enable_sandbox_services.yml` — Docker & Samba persistence
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — workload

### Systemd Units

The EE Kanban web server runs as `ee-kanban-web.service`:

- **User:** `maynard`
- **WorkingDirectory:** `/srv/ee-workspace/web`
- **ExecStart:** `/usr/bin/python3 -m http.server 8088`
- **Restart:** `always`
- **WantedBy:** `multi-user.target`

### Docker Workloads

The `enable_sandbox_services.yml` playbook also launches a Docker Compose stack from `/mnt/ssd/ee-kanban` via `docker compose up -d`. The Nginx container (`sandbox_nginx.yml`) uses `nginx:alpine` with `restart_policy: unless-stopped` and maps host port 8088 → container port 80.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning workloads are managed ad-hoc via playbooks rather than declarative service definitions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed before the real root filesystem is mounted. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which blocks are no longer in use so it can internally clean them. `nodiscard` disables this, often used over USB where TRIM isn't reliably supported. |
| **UAS** | USB Attached SCSI — a protocol for faster USB storage. The `:u` quirk flag disables UAS for devices that have compatibility issues. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points the OS should mount at boot. |
| **Samba / smbd** | Samba provides file-sharing (SMB/CIFS protocol) between Linux and other OSes. `smbd` is the daemon that serves shares. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — the network protocol used for shared access to files, printers, and serial ports. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:44 PM EST.*
