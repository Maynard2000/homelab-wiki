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

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The config file includes a comment documenting the disable-patch-re-enable workflow.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, mounts it to `/mnt/ssd`, then persists the fstab entry *inside the overlayroot base image* using `overlayroot-chroot`. This two-step approach (mount now, persist in base) is necessary because direct fstab edits would be lost on reboot.

**`fix_sandbox_usb_quirk.yml`** prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then triggers a reboot with a 120-second timeout.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the base image, then starts both services in the live overlay. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web.service`) |
| Samba (`smbd`) | 445 | Native service |
| Docker | — | Native service |

The Nginx container runs `nginx:alpine`, maps host port 8088 to container port 80, and uses `restart_policy: unless-stopped`. The playbook includes a verification loop that polls `http://<host>:8088` up to 10 times with 2-second delays.

The EE Kanban web service is a systemd unit running `python3 -m http.server 8088` from `/srv/ee-workspace/web`, configured to restart on failure. A companion Samba share exposes `/srv/ee-workspace` to user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** — overlayroot hook mounts tmpfs overlay on read-only base.
2. **Kernel** — USB quirk forces `174c:55aa` device to use `u` (unusual) storage protocol.
3. **systemd** — fstab mounts `LABEL=ee-ssd` at `/mnt/ssd`; Docker and smbd start.
4. **Docker Compose** — `ee-kanban` stack launches from `/mnt/ssd/ee-kanban`.

### Ansible Execution Order

For a fresh sandbox build, run playbooks in this sequence:

1. `fix_sandbox_usb_quirk.yml` — ensures SSD is reliably detected
2. `setup_sandbox_ssd.yml` — formats and mounts persistent storage
3. `sandbox-immutable.yml` — enables the immutable root filesystem
4. `enable_sandbox_services.yml` — enables Docker/Samba in base image
5. `sandbox_nginx.yml` — deploys the Nginx container
6. `deploy_ee_kanban_sandbox.yml` — configures Samba share and Kanban web

### Drift Status

The node reports **zero drift**: all three defined roles are detected, status is `active`, and no services are defined in the profile YAML (services are managed entirely through playbooks rather than declarative profile entries).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, making the base OS immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem, the standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard operations, often needed for USB-attached storage. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or protocol issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **overlayroot-chroot** | A command that lets you enter and modify the *base* (read-only) image beneath the overlay, so changes persist across reboots. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying software. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node; zero drift means reality matches intent. |
| **Samba (smbd)** | A service that provides file sharing over SMB/CIFS protocol, allowing Linux to share files with Windows and other systems. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **systemd** | The default init system and service manager on modern Linux distributions. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:17 AM EST.*
