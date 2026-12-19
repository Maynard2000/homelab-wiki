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
| `ee-kanban-web` | 8088 | systemd (Python HTTP) |
| `nginx_sandbox` | 8088→80 | Docker container |
| `smbd` | 445 | Samba (SMB) |
| `docker` | — | Container runtime |

The `ee-kanban-web` service runs as user `maynard`, serves static HTML from `/srv/ee-workspace/web`, and uses `Restart=always` for resilience. The Nginx container (`nginx:alpine`) maps host port 8088 to container port 80 with an `unless-stopped` restart policy.

### Samba Share

An authenticated Samba share exposes `/srv/ee-workspace` for the `maynard` user with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Working with the Immutable Root

Because the root resets on reboot, persistent service enablement requires writing into the base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This pattern is used in `enable_sandbox_services.yml` to ensure Docker and Samba survive reboots. Similarly, the SSD fstab entry is persisted inside the chroot so the mount is restored automatically.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook → mounts tmpfs overlay on read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via chroot) → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, smbd, ee-kanban-web.

### Key Deployment Steps

| Step | Command / Method |
|---|---|
| Install overlayroot | `apt: overlayroot` + `update-initramfs -u` |
| Format SSD | `mkfs.ext4 -L ee-ssd -E nodiscard /dev/sda1` |
| Persist fstab | `overlayroot-chroot` → append to `/etc/fstab` |
| Enable services | `overlayroot-chroot` → `systemctl enable` |
| Deploy Kanban | `docker compose up -d` from `/mnt/ssd/ee-kanban` |

### Drift Status

The node reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node YAML's service list; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SMB / smbd** | Server Message Block protocol; `smbd` is the daemon that provides file-sharing (like Windows network shares) on Linux. |
| **ext4** | Fourth Extended filesystem — a standard Linux filesystem format. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard operations, often needed over USB where TRIM isn't supported. |
| **USB quirk** | A kernel flag that forces specific USB device behavior (here, `u` = use the `usb-storage` driver instead of UAS) to avoid enumeration failures. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The init system and service manager on modern Linux; manages startup, dependencies, and restarts of services. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |
| **drift** | The difference between declared (defined) configuration and what's actually running (detected) on a node. |
| **chroot** | Change root — temporarily changing the apparent root directory; here used to write into the persistent base image beneath the overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:30 PM EST.*
