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
| EE Kanban web | 8088 | systemd + Python HTTP |
| Samba (`smbd`) | — | Native, auth required |
| Docker | — | Native |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; they are mutually exclusive workloads.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `[ee-workspace]`
- **Path:** `/srv/ee-workspace`
- **Access:** User `maynard` only (no guest access)
- **Permissions:** Files `0664`, directories `0775`

### Docker Workloads

Docker is enabled inside the overlayroot base image via `overlayroot-chroot`, ensuring the service persists across reboots. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped` and maps host port 8088 to container port 80. A separate `ee-kanban` compose stack runs from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted inside the base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Docker** and **smbd** start as enabled services.

### Key Deployment Steps

**Immutable root setup** (`sandbox-immutable.yml`):

- Installs the `overlayroot` package via apt.
- Writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`.
- Runs `update-initramfs -u` to activate the hook.

**SSD provisioning** (`setup_sandbox_ssd.yml`):

- Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`.
- Mounts immediately and persists the fstab entry inside the overlayroot base image using `overlayroot-chroot`.

**Service enablement** (`enable_sandbox_services.yml`):

- Uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the base image so they survive reboots.
- Starts both services in the current session.

**USB quirk fix** (`fix_sandbox_usb_quirk.yml`):

- Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex guard to avoid duplication.
- Triggers a reboot with a 120-second timeout.

### Drift Status

The node reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node YAML's `services` block; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — everything is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard, journaled Linux filesystem known for reliability. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally optimize storage. Disabled here (`nodiscard`) because USB enclosures often don't support it reliably. |
| **USB quirk** | A kernel-level workaround for hardware that doesn't enumerate or behave correctly with default drivers. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba (smbd)** | A service that provides file sharing over the SMB/CIFS protocol, allowing Linux machines to share files with Windows, macOS, and other Linux systems. |
| **Ansible playbook** | A YAML file defining a set of tasks to automate configuration management on remote machines. |
| **fstab** | `/etc/fstab` — a system file listing filesystems to mount at boot. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Drift** | The difference between the desired (defined) state and the actual (detected) state of a system. Zero drift means everything matches intent. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:36 AM EST.*
