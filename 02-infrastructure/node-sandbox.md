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
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web target port **8088**. Only one can bind at a time; the other must be stopped or remapped before starting the second.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (no guest access)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts a Docker Compose stack from `/mnt/ssd/ee-kanban` via `docker compose up -d`. Docker itself is enabled inside the overlayroot base image using `overlayroot-chroot` so the enablement persists across reboots.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the overlayroot hook — root becomes a tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key Playbook Details

**`sandbox-immutable.yml`** — Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, then runs `update-initramfs -u` to activate the hook.

**`setup_sandbox_ssd.yml`** — Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the overlayroot base image via `overlayroot-chroot`.

**`fix_sandbox_usb_quirk.yml`** — Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex guard that avoids duplication, then reboots with a 120-second timeout.

**`enable_sandbox_services.yml`** — Uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the base image, then starts both services in the live overlay.

**`sandbox_nginx.yml`** — Installs `docker.io`, adds user `maynard` to the `docker` group, pulls `nginx:alpine`, runs it with port mapping `8088:80`, and verifies HTTP 200 on port 8088 with up to 10 retries.

**`deploy_ee_kanban_sandbox.yml`** — Configures the Samba share via `blockinfile`, creates a systemd unit (`ee-kanban-web.service`) that runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`, and restarts both `smbd` and the web service.

### Drift Status

| Field | Value |
|---|---|
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | none |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **DRIFT** | The difference between *defined* (intended) state and *detected* (actual) state of a node. Zero drift means reality matches intent. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **fstab** | `/etc/fstab` — the file that tells Linux which disk partitions to mount at boot and where. |
| **initramfs** | Initial RAM Filesystem — a small filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative code (here, Ansible YAML) rather than manual steps. |
| **systemd** | The default init system and service manager on modern Linux; handles boot, service lifecycle, and dependencies. |
| **tmpfs** | Temporary Filesystem — a filesystem that lives in RAM. Fast, but all data is lost on reboot. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally clean them. Disabled here (`nodiscard`) because USB-connected SSDs may not support it reliably. |
| **USB quirk** | A kernel-level workaround applied to a specific USB device (identified by vendor:product ID) to fix enumeration or compatibility issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:13 AM EST.*
