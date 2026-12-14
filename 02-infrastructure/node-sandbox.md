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
| Nginx (`nginx:alpine`) | 8088→80 | Docker container |
| EE Kanban web | 8088 | systemd + Python |
| Samba (`smbd`) | 445 | Native service |
| Docker | — | Native service |

The Nginx container (`nginx_sandbox`) runs `nginx:alpine` with restart policy `unless-stopped`, mapping host port 8088 to container port 80. The EE Kanban static web server runs as a systemd unit (`ee-kanban-web.service`) using `python3 -m http.server 8088` from `/srv/ee-workspace/web`, running as user `maynard` with `Restart=always`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured in `/etc/samba/smb.conf`:

- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (guest access disabled)
- **Permissions:** `create mask 0664`, `directory mask 0775`
- **Force user:** `maynard`

### Overlayroot-Aware Service Management

Because the root filesystem is read-only, enabling services requires writing through `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the systemd symlinks into the persistent base image rather than the ephemeral overlay. The SSD mount entry in `/etc/fstab` is persisted the same way.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook (installed by `update-initramfs -u`).
2. **Kernel** applies USB quirk from `cmdline.txt`, enumerating the ASMedia SSD.
3. **systemd** mounts `/mnt/ssd` via the `LABEL=ee-ssd` fstab entry.
4. **Services** start: Docker, Samba, and `ee-kanban-web`.

### Playbook Execution Order

| Step | Playbook | Notes |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Installs overlayroot, rebuilds initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patches cmdline.txt, reboots |
| 3 | `setup_sandbox_ssd.yml` | Formats, mounts, persists fstab |
| 4 | `enable_sandbox_services.yml` | Enables Docker & Samba persistently |
| 5 | `sandbox_nginx.yml` | Deploys Nginx container on port 8088 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web service |

### Key systemd Units

**`ee-kanban-web.service`** — deployed by `deploy_ee_kanban_sandbox.yml`:

- `After=network.target`
- `User=maynard`
- `WorkingDirectory=/srv/ee-workspace/web`
- `ExecStart=/usr/bin/python3 -m http.server 8088`
- `Restart=always`
- `WantedBy=multi-user.target`

### Drift Status

The node reports **zero drift** — all defined roles match detected state, and status is `active` across defined, detected, and future states. No loaded models are associated with this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, discarding all changes at reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed to mount the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — persistent flash storage. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (here, ensuring the ASMedia bridge enumerates reliably). |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard operations, often used over USB where TRIM is unreliable. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot. |
| **systemd** | The init system and service manager used by modern Linux distributions. |
| **Samba / smbd** | Software that implements SMB/CIFS file sharing on Linux, allowing Windows and other clients to access files. |
| **Nginx** | A high-performance web server and reverse proxy, here running in a Docker container. |
| **Docker** | A platform for running applications in isolated containers. |
| **drift** | The difference between defined (intended) state and detected (actual) state in infrastructure management. |
| **Ansible playbook** | A YAML file defining a set of tasks to configure or deploy on target hosts. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:36 PM EST.*
