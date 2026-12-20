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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd unit |
| Samba (`smbd`) | — | systemd service |
| Docker | — | systemd service |

The Nginx container runs `nginx:alpine`, mapping host port `8088` to container port `80`. The EE Kanban static web server uses `python3 -m http.server` on port `8088`, serving from `/srv/ee-workspace/web`. Both services share port 8088, so only one can be active at a time.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. File masks are set to `0664` (files) and `0775` (directories).

### Working Inside the Immutable Root

Because the root is read-only, persistent system changes (enabling services, editing `/etc/fstab`) must be written into the base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This chroots into the underlying read-only layer so changes survive reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via the `LABEL=ee-ssd` fstab entry.
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format SSD, mount, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable Docker/Samba in base image, start them |
| 5 | `sandbox_nginx.yml` | Pull & run Nginx container, verify HTTP 200 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba share, deploy Kanban web unit |

### Systemd Units

The `ee-kanban-web.service` runs as user `maynard`, executes `python3 -m http.server 8088` from the workspace directory, and is set to `Restart=always`. It is enabled via `WantedBy=multi-user.target`.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles are detected, and the node status is `active` across defined, detected, and future states. No services are formally defined in the profile yet; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **SSD** | Solid State Drive — flash-based storage with no moving parts. |
| **USB quirk** | A kernel flag that forces specific behavior for a USB device (here, `u` = use usb-storage driver instead of UAS). |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard operations, useful over USB bridges that don't support them. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (Windows file sharing). `smbd` is the daemon. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Docker** | A platform for running applications in isolated containers. |
| **Nginx** | A high-performance web server and reverse proxy. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **chroot** | Change root — temporarily change the apparent root directory for a process, used here to write to the base image. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:46 PM EST.*
