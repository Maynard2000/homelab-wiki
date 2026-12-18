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
| `setup_sandbox_ssd.yml` | Format & persist USB SSD mount |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service: EE Kanban Web

The `deploy_ee_kanban_sandbox.yml` playbook sets up two services:

1. **Authenticated Samba share** — exports `/srv/ee-workspace` to user `maynard` with `force user = maynard`, masks `0664`/`0775`.
2. **Static web server** — a systemd unit (`ee-kanban-web.service`) runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`, set to `Restart=always`.

### Nginx Container

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` Docker container (`nginx_sandbox`) mapping host port **8088** → container port **80**, with `restart_policy: unless-stopped`. It includes a health-check loop that polls `http://<host>:8088` until HTTP 200 is returned.

### Enabling Services on an Immutable Root

Because the root filesystem is read-only, enabling services requires writing into the **base image** via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This ensures the enablement persists across reboots even though the live overlay is ephemeral.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Nginx (container) | 8088 | HTTP |
| EE Kanban web | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both Nginx and EE Kanban web bind to port 8088 — they cannot run simultaneously without a port conflict.

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `python3 -m http.server` | `multi-user.target` |
| `docker.service` | Docker daemon | enabled via overlayroot-chroot |
| `smbd.service` | Samba daemon | enabled via overlayroot-chroot |

### Boot & Kernel Configuration

The file `/boot/firmware/cmdline.txt` carries the USB quirk parameter:

```
usb-storage.quirks=174c:55aa:u
```

The `fix_sandbox_usb_quirk.yml` playbook idempotently prepends this string (using a negative-lookahead regex) and triggers a reboot with a 120-second timeout.

### Typical Provisioning Order

1. `fix_sandbox_usb_quirk.yml` — ensure SSD is reliably detected
2. `setup_sandbox_ssd.yml` — format, mount, and persist fstab entry
3. `sandbox-immutable.yml` — install overlayroot, rebuild initramfs
4. `enable_sandbox_services.yml` — enable Docker/Samba in base image
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploy workloads

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that mounts a read-only base filesystem with a writable overlay, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM tells an SSD which blocks are no longer in use; `nodiscard` disables this (useful over USB where TRIM may be unreliable). |
| **USB quirk** | A kernel parameter that forces a specific driver behavior for a given USB device ID, working around enumeration or protocol bugs. |
| **Samba / smbd** | An open-source implementation of SMB/CIFS networking, allowing Linux machines to share files with Windows and other systems. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines over SSH. |
| **Drift** | The difference between defined (desired) state and detected (actual) state on a node. Zero drift means the node matches its declared configuration. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:43 PM EST.*
