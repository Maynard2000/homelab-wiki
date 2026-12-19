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
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web service |
| `sandbox_nginx.yml` | Docker-based Nginx reverse proxy |

### Key Services & Ports

| Service | Port | Mechanism |
|---|---|---|
| Nginx (container) | `8088` | Docker, `nginx:alpine` |
| EE Kanban web | `8088` | systemd, `python3 -m http.server` |
| Samba (`smbd`) | 445 | systemd, persistent via overlay |
| Docker | — | systemd, persistent via overlay |

> **Note:** Both Nginx and EE Kanban web target port `8088`. Only one can bind at a time — coordinate which service is active.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`.

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys a standalone `nginx:alpine` container with `restart_policy: unless-stopped`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook — root becomes tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (`LABEL=ee-ssd`).
4. **systemd** starts `docker.service`, `smbd.service`, and `ee-kanban-web.service`.

### Persisting Changes on an Immutable Root

Because the root resets on reboot, persistent configuration changes must be written into the **base image** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This technique is used in both `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` to write fstab entries and enable services inside the read-only base.

### Applying the USB Quirk

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex guard (idempotent — won't duplicate), then reboots with a 120-second timeout.

### Nginx Verification

`sandbox_nginx.yml` includes a post-deploy health check: it polls `http://{{ ansible_host }}:8088` from localhost, retrying up to 10 times with a 2-second delay, expecting HTTP 200.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed before the real root filesystem is available. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them. Disabled here (`nodiscard`) because USB-connected SSDs may not support it reliably. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device (by vendor:product ID) to work around enumeration or protocol issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot, where, and with what options. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol, compatible with Windows, macOS, and other Linux systems. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Ansible playbook** | A YAML file containing ordered tasks that Ansible executes on target hosts to configure or deploy software. |
| **Drift** | The difference between the *defined* (desired) state and the *detected* (actual) state of a node. Zero drift means reality matches intent. |
| **`overlayroot-chroot`** | A command that lets you enter and modify the underlying read-only base image from within the running overlay, so changes persist across reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:09 AM EST.*
