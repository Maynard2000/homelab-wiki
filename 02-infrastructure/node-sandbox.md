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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service: EE Kanban Web

A static web server serves Kanban HTML from `/srv/ee-workspace/web` on **port 8088** via a systemd unit (`ee-kanban-web.service`). It runs as user `maynard` using `python3 -m http.server` with `Restart=always`.

### Samba Share

An authenticated Samba share (`[ee-workspace]`) exposes `/srv/ee-workspace` restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

### Docker Workloads

Docker is enabled inside the overlay via `overlayroot-chroot` so that `systemctl enable docker.service` persists across reboots. An Nginx container (`nginx:alpine`) maps host port **8088** to container port **80** with `restart_policy: unless-stopped`. A Docker Compose stack for `ee-kanban` runs from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Nginx (container) | 8088 | HTTP |
| EE Kanban web | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

| Unit | Trigger |
|---|---|
| `ee-kanban-web.service` | `network.target` |
| `docker.service` | Enabled via overlayroot-chroot |
| `smbd.service` | Enabled via overlayroot-chroot |

### Playbook Execution Order

1. **`fix_sandbox_usb_quirk.yml`** — patches `cmdline.txt`, reboots (120 s timeout)
2. **`sandbox-immutable.yml`** — installs overlayroot, writes `/etc/overlayroot.conf`, rebuilds initramfs
3. **`setup_sandbox_ssd.yml`** — formats `/dev/sda1` as ext4, mounts to `/mnt/ssd`, persists fstab inside overlay
4. **`enable_sandbox_services.yml`** — enables Docker & Samba inside the persistent base image
5. **`sandbox_nginx.yml`** — pulls `nginx:alpine`, runs container, verifies HTTP 200 on port 8088
6. **`deploy_ee_kanban_sandbox.yml`** — configures Samba share, deploys Kanban web unit

### Overlayroot-Chroot Pattern

Because the root is read-only, services that need persistent `systemctl enable` state must be configured inside the base image using:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes to the underlying SD-card filesystem rather than the ephemeral overlay.

### Drift Status

The node YAML reports `drift: none` — all defined roles match detected reality. No services are formally defined in the node profile; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that mounts the real root; overlayroot hooks in here. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM tells an SSD which blocks are no longer in use; `nodiscard` disables this (useful over USB where TRIM is unreliable). |
| **USB quirk** | A kernel parameter that forces a specific driver behavior for a given USB device ID, fixing enumeration or compatibility issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **Samba / smbd** | An open-source implementation of SMB/CIFS networking, allowing Linux to share files with Windows and other systems. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a single YAML file. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Ansible playbook** | A YAML file describing a set of tasks to automate configuration management on remote hosts. |
| **Drift** | The difference between declared (defined) configuration and observed (detected) reality on a node. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:30 AM EST.*
