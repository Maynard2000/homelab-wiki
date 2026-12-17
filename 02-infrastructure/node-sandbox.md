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
| Samba (`smbd`) | — | Native service |
| Docker | — | Native service |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time; they serve different purposes and are not meant to run simultaneously.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** User `maynard` only (guest access disabled)
- **Permissions:** `0664` file mask, `0775` directory mask

### Docker Workloads

The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to persistently enable Docker and Samba inside the read-only base image. It also starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, creating the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (`LABEL=ee-ssd`).
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Patterns

**Persisting changes to the base image:** Because the root is read-only, standard `systemctl enable` won't survive reboots. The `enable_sandbox_services.yml` playbook works around this by running `overlayroot-chroot /bin/bash -c 'systemctl enable ...'` to write into the underlying base filesystem.

**USB quirk fix:** The `fix_sandbox_usb_quirk.yml` playbook uses a regex replace to prepend the quirk string to `/boot/firmware/cmdline.txt`, then triggers a reboot with a 120-second timeout.

**Nginx verification:** The `sandbox_nginx.yml` playbook includes a health-check loop — it polls `http://<host>:8088` up to 10 times with 2-second delays, delegating the check to `localhost` to avoid network dependency issues.

### Systemd Unit: EE Kanban Web

```ini
[Unit]
Description=EE Kanban Static Web Server
After=network.target

[Service]
User=maynard
WorkingDirectory=/srv/ee-workspace/web
ExecStart=/usr/bin/python3 -m http.server 8088
Restart=always

[Install]
WantedBy=multi-user.target
```

This unit is deployed by `deploy_ee_kanban_sandbox.yml` and auto-restarts on failure.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **tmpfs** | A temporary filesystem that lives in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed before the real root filesystem is available. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which blocks are no longer in use. `nodiscard` disables it, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel flag that forces specific behavior for a USB device (here, `u` forces USB-storage mode for the ASMedia bridge). |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol, compatible with Windows, macOS, and Linux clients. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Ansible playbook** | A YAML file containing a list of tasks that Ansible executes on target hosts. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means the system matches its configuration exactly. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:36 AM EST.*
