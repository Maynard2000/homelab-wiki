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
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, auth for `maynard` |
| Docker | — | Native, enabled via overlayroot-chroot |

The Nginx container maps host port `8088` to container port `80` with an `unless-stopped` restart policy. The EE Kanban web service serves static HTML from `/srv/ee-workspace/web` on the same port `8088` — these two are mutually exclusive and should not run simultaneously.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** `maynard` only (guest access disabled)
- **Permissions:** `create mask 0664`, `directory mask 0775`

### Overlayroot-Chroot Pattern

Because the root filesystem is read-only, enabling services requires writing into the base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern to persist `systemctl enable` calls for Docker and Samba inside the underlying rootfs, surviving reboots.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Docker** and **smbd** start (enabled in base image via overlayroot-chroot).
5. **ee-kanban-web.service** starts the Python HTTP server on port 8088.

### Key Deployment Commands

| Action | Command |
|---|---|
| Apply immutable root | `ansible-playbook sandbox-immutable.yml` |
| Patch base OS | `ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled` |
| Format SSD | `ansible-playbook setup_sandbox_ssd.yml` |
| Fix USB quirk | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Enable services | `ansible-playbook enable_sandbox_services.yml` |
| Deploy Nginx | `ansible-playbook sandbox_nginx.yml` |
| Deploy Kanban | `ansible-playbook deploy_ee_kanban_sandbox.yml` |

### systemd Units

The `ee-kanban-web.service` unit runs as user `maynard`, executes `/usr/bin/python3 -m http.server 8088` from `/srv/ee-workspace/web`, and is configured with `Restart=always` and `WantedBy=multi-user.target`.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected state, and no services are defined at the profile level (they are managed entirely through playbooks).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the system immutable by default. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **SSD** | Solid-State Drive — persistent flash-based storage. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, helping maintain performance. Disabled here (`nodiscard`) because USB enclosures often don't support it reliably. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points the OS should mount at boot. |
| **systemd** | The init system and service manager used by modern Linux distributions. |
| **smbd** | The Samba daemon that provides file and print sharing over SMB/CIFS protocol. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — a network file-sharing protocol. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means the system matches its configuration exactly. |
| **overlayroot-chroot** | A command that enters the underlying read-only base image's filesystem, allowing persistent changes (like enabling services) that survive reboots. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable configuration files rather than manual processes. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:03 PM EST.*
