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

**Overlayroot** (`sandbox-immutable.yml`): The playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the hook activates at boot. The config file is annotated with instructions for base-OS updates.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. Creates `/mnt/ssd`, mounts it immediately, then uses `overlayroot-chroot` to persist the fstab entry inside the read-only base image — ensuring the mount survives reboots.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex guard that avoids duplication, then reboots with a 120-second timeout.

**Service Persistence** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` alone won't persist. This playbook uses `overlayroot-chroot` to enable `docker.service` and `smbd.service` inside the base image, then starts them in the live overlay. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Method |
|---|---|---|
| Nginx (Docker) | `8088` → `80` | `nginx:alpine` container |
| EE Kanban Web | `8088` | `python3 -m http.server` |
| Samba (`smbd`) | `445` | Native, share `ee-workspace` |
| Docker | — | `docker.io` package |

> **Note:** Both Nginx and EE Kanban web bind to host port `8088`. Only one can be active at a time; the other must be stopped or remapped.

The Samba share `[ee-workspace]` points to `/srv/ee-workspace`, is writable, restricted to user `maynard`, and uses `force user = maynard` with `0664`/`0775` masks.

### Nginx Container (`sandbox_nginx.yml`)

Runs `nginx:alpine` as a Docker container named `nginx_sandbox` with restart policy `unless-stopped`. The playbook adds user `maynard` to the `docker` group, starts Docker, launches the container mapping `8088:80`, then polls `http://{{ ansible_host }}:8088` with up to 10 retries (2-second delay) to confirm HTTP 200.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads `overlayroot` hook → mounts read-only base + tmpfs overlay.
2. **Kernel** reads `/boot/firmware/cmdline.txt` → applies USB quirk for ASMedia device.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Systemd Units

The `ee-kanban-web.service` is deployed by `deploy_ee_kanban_sandbox.yml`:

- **Type:** `simple`, runs as user `maynard`
- **ExecStart:** `/usr/bin/python3 -m http.server 8088`
- **WorkingDirectory:** `/srv/ee-workspace/web`
- **Restart:** `always`
- **WantedBy:** `multi-user.target`

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles are detected, status is `active`, and no services are defined at the profile level (services are managed entirely through playbooks).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux filesystem for hard drives and SSDs. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which data blocks are no longer in use so it can internally clean them. `nodiscard` disables this, often needed over USB where TRIM isn't reliably supported. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or driver issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **Samba / smbd** | Samba is a software suite that lets Linux share files and printers over SMB/CIFS (the Windows file-sharing protocol). `smbd` is the daemon that handles file-sharing requests. |
| **Docker Com

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:43 PM EST.*
