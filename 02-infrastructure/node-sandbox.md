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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD, persist fstab |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to `cmdline.txt` |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, then rebuilds the initramfs (`update-initramfs -u`) so the hook activates at boot. The config file includes a comment documenting the disable-patch-re-enable workflow.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`. Creates `/mnt/ssd`, mounts it immediately, then uses `overlayroot-chroot` to write the fstab entry into the persistent base image — a critical step since direct writes to the root would be lost on reboot.

**Service Persistence** (`enable_sandbox_services.yml`): Because the root is read-only, enabling services requires `overlayroot-chroot` to run `systemctl enable` inside the base image. Docker and Samba are enabled this way, then started in the live session. The `ee-kanban` Docker Compose stack is launched from `/mnt/ssd/ee-kanban`.

**Nginx Container** (`sandbox_nginx.yml`): Runs `nginx:alpine` via Docker, mapping host port **8088** to container port 80. Includes a health-check loop that polls `http://<host>:8088` until it returns HTTP 200.

**EE Kanban** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only) and deploys a systemd unit (`ee-kanban-web.service`) that runs `python3 -m http.server 8088` from the workspace web directory.

### Ports

| Service | Port | Protocol |
|---|---|---|
| Nginx (Docker) | 8088 | HTTP |
| EE Kanban web | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both Nginx and EE Kanban target port 8088. Only one can bind at a time; the other must be stopped or remapped.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`), mounting `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and any enabled units.

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `python3 -m http.server` | `multi-user.target` |
| `docker.service` | Docker daemon | Enabled via overlayroot-chroot |
| `smbd.service` | Samba daemon | Enabled via overlayroot-chroot |

### Operational Workflow

To patch the base OS:

```bash
# 1. Disable overlay
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled

# 2. Reboot — root is now writable
ssh sandbox reboot

# 3. Apply patches, update packages

# 4. Re-enable overlay
ansible-playbook sandbox-immutable.yml

# 5. Reboot — root is immutable again
ssh sandbox reboot
```

### Drift Status

The node reports **zero drift**: all three defined roles are detected, status is `active`, and no loaded models are present. The node is fully aligned with its declared intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **USB** | Universal Serial Bus — the external port standard used to connect the SSD. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use so they can be internally cleaned up. |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem whose contents vanish on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into RAM during early boot to prepare the real root. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points the OS should mount at boot. |
| **SMB / Samba** | Server Message Block protocol; Samba is the Linux implementation that lets the Pi share files over the network. |
| **Docker** | A platform for running applications in isolated containers. |
| **Nginx** | A high-performance web server and reverse proxy, often run in a lightweight container. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift means perfect alignment. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:14 AM EST.*
