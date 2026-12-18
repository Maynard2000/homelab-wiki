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

**Overlayroot** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, then runs `update-initramfs -u` to activate the hook. The config file includes a comment documenting the disable-patch-re-enable workflow.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`. Creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot` — a chroot into the underlying rootfs that survives reboots.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots with a 120-second timeout.

**Service Enablement** (`enable_sandbox_services.yml`): Uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent base image, then starts both services in the live overlay. Also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**Nginx Container** (`sandbox_nginx.yml`): Ensures Docker is installed, adds user `maynard` to the `docker` group, then runs `nginx:alpine` as container `nginx_sandbox` with port mapping `8088:80`. Includes a verification loop that polls `http://<host>:8088` until HTTP 200.

**EE Kanban** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share `[ee-workspace]` at `/srv/ee-workspace` (user `maynard`, no guest access), and creates a systemd unit `ee-kanban-web.service` running `python3 -m http.server 8088` from the workspace web directory.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can run at a time; the active deployment depends on which playbook was run last.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook — root becomes a tmpfs overlay on the read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Enabled services** (Docker, smbd) start automatically. Container workloads (ee-kanban) require manual or scripted `docker compose up`.

### Operational Workflow

To make persistent changes (e.g., enable a new service):

```bash
# Run playbook that uses overlayroot-chroot for persistence
ansible-playbook enable_sandbox_services.yml

# Or manually:
overlayroot-chroot systemctl enable <service>
```

To update the base OS image:

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# Reboot, apply patches, then re-enable overlay
```

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all three defined roles are detected, status is `active`, and no services are defined in the profile (services are managed entirely through playbooks rather than declared in the node YAML).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | Temporary file system — a filesystem that lives in RAM, offering fast reads/writes but losing all data on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable by default. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot, before the real root filesystem is mounted. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard operations, commonly used for USB-attached storage where TRIM is unreliable. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (identified by vendor:product ID), often to fix enumeration or protocol issues. |
| **fstab** | Filesystem table (`/etc/fstab`) — a configuration file listing filesystems to mount at boot. |
| **overlayroot-chroot** | A command that chroots into the underlying read-only base image beneath the overlay, allowing persistent edits that survive reboots. |
| **Samba / smbd** | A free reimplementation of SMB/CIFS networking protocols, allowing Linux to share files and printers with Windows and other systems. |
| **D

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:57 PM EST.*
