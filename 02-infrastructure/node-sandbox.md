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
| `setup_sandbox_ssd.yml` | Format and persist USB SSD mount |
| `fix_sandbox_usb_quirk.yml` | Apply kernel USB quirk for SSD |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, share `ee-workspace` |
| Docker | — | Native, enabled via overlayroot-chroot |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` with `force user = maynard` and `create mask = 0664`. The Kanban web server runs as a systemd unit (`ee-kanban-web.service`) serving static HTML from `/srv/ee-workspace/web` on port 8088.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent system changes (fstab entries, enabled services) must be written into the **base image** using `overlayroot-chroot`. This command drops into a chroot of the underlying read-only filesystem, allowing edits that survive the next reboot. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `LABEL=ee-ssd` (fstab entry persisted in base image).
4. **Services** start: Docker, smbd, ee-kanban-web.

### Key Deployment Steps

| Step | Method |
|---|---|
| Format SSD | `setup_sandbox_ssd.yml` → ext4, `-E nodiscard` |
| Persist fstab | `overlayroot-chroot` writes to base `/etc/fstab` |
| Enable services | `overlayroot-chroot` → `systemctl enable` |
| Deploy containers | `docker compose up -d` from `/mnt/ssd/ee-kanban` |
| Nginx container | `community.docker.docker_container`, restart `unless-stopped` |

### Verification

The `sandbox_nginx.yml` playbook includes a post-deploy health check: it polls `http://{{ ansible_host }}:8088` with up to 10 retries (2s delay) expecting HTTP 200, delegating the check to localhost to avoid loopback issues on the Pi.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents exist only until reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot that contains drivers and hooks needed to mount the real root. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which blocks are no longer in use. `nodiscard` disables it, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or protocol bugs. |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points the OS should mount at boot. |
| **Samba / smbd** | Samba provides file-sharing over SMB/CIFS protocol (Windows-compatible). `smbd` is the daemon that serves shares. |
| **systemd unit** | A configuration file that tells systemd how to start, stop, and manage a service or process. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means reality matches intent. |
| **chroot** | Change root — temporarily change the apparent root directory for a process, here used to edit the underlying base image beneath the overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:37 PM EST.*
