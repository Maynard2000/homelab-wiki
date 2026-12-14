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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD persistently |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, auth-gated |
| Docker | — | systemd |

The Nginx container runs `nginx:alpine` with restart policy `unless-stopped`, mapping host port 8088 to container port 80. The EE Kanban web service uses `python3 -m http.server 8088` serving from `/srv/ee-workspace/web`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. Guest access is disabled. The share is writable with masks `0664`/`0775`.

### Overlayroot-Chroot Pattern

Because the root is read-only, enabling services or editing `/etc/fstab` requires the `overlayroot-chroot` wrapper. This executes commands inside the persistent base image rather than the ephemeral overlay:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This pattern is used in both `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` to persist fstab entries and service enablement across reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `LABEL=ee-ssd` (fstab entry persisted in base).
4. **Services** start: Docker, smbd, ee-kanban-web.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot (120s timeout) |
| 3 | `setup_sandbox_ssd.yml` | Format ext4, mount, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd via chroot, start ee-kanban |
| 5 | `sandbox_nginx.yml` | Pull image, run container, verify HTTP 200 |

### Systemd Units

The `ee-kanban-web.service` unit runs as user `maynard`, working directory `/srv/ee-workspace/web`, with `Restart=always` and `WantedBy=multi-user.target`. It is reloaded and restarted via Ansible handlers after deployment.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the profile's service list, indicating they are managed ad-hoc via playbooks rather than declared in the infrastructure profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile — data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — non-volatile flash storage with no moving parts. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that forces special handling of a USB device that doesn't enumerate correctly by default. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices to mount at boot. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **smbd** | The Samba daemon that provides file and print sharing over SMB/CIFS protocol. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols. |
| **Nginx** | A high-performance web server and reverse proxy. |
| **Docker** | A platform for running applications in isolated containers. |
| **drift** | The difference between declared (defined) infrastructure state and actual (detected) state. Zero drift means they match. |
| **chroot** | Change root — temporarily altering the apparent root directory for a process, here used to write to the persistent base image. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:55 PM EST.*
