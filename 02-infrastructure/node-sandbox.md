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
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): The playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the hook activates at boot.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, mounts it at `/mnt/ssd`, then uses `overlayroot-chroot` to persist the fstab entry inside the read-only base image — ensuring the mount survives reboots.

**Service Enablement** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` alone won't persist. This playbook uses `overlayroot-chroot` to enable `docker.service` and `smbd.service` inside the base image, then starts them in the live overlay.

**Nginx Container** (`sandbox_nginx.yml`): Deploys `nginx:alpine` via Docker, mapping host port **8088** to container port **80**. Includes a health-check loop that polls until HTTP 200 is returned.

**EE Kanban** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only) and a systemd static web service (`ee-kanban-web.service`) serving Kanban HTML on port **8088** via `python3 -m http.server`.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (Docker) | 8088 | Container |
| EE Kanban Web | 8088 | systemd |
| Samba (smbd) | 445 | Native |
| Docker | — | Native |

> **Note:** Both Nginx and EE Kanban web bind to port 8088 — only one should run at a time.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, creating the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via the persisted fstab entry.
4. **Services** start: Docker, Samba, and any enabled units.

### Applying Changes

Since the root resets on every reboot, all persistent changes must be written into the base image via `overlayroot-chroot`. The workflow for OS updates:

```bash
# 1. Disable overlay
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled

# 2. Reboot and patch
ssh sandbox && sudo apt update && sudo apt upgrade -y

# 3. Re-enable overlay
ansible-playbook sandbox-immutable.yml
```

### Systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `/etc/systemd/system/` | `deploy_ee_kanban_sandbox.yml` |

The Kanban web unit runs as user `maynard`, serves from `/srv/ee-workspace/web`, and restarts on failure (`Restart=always`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that prepares the real root filesystem (including setting up overlays). |
| **ext4** | Fourth Extended filesystem — the standard Linux filesystem for disks and SSDs. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which blocks are no longer in use so it can internally clean them. `nodiscard` disables this, often needed over USB bridges that don't support TRIM. |
| **USB quirk** | A kernel flag that forces a specific driver behavior for a particular USB device, working around enumeration or compatibility bugs. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot, where, and with what options. |
| **Samba (smbd)** | A service that lets Linux share files over the SMB/CIFS protocol, commonly used for Windows file sharing. |
| **systemd** | The init system and service manager on modern Linux — responsible for starting services, managing boot order, and handling unit files. |
| **Ansible playbook** | A YAML file defining a sequence of automation tasks. Playbooks are idempotent — running them multiple times produces the same result. |
| **Drift** | The difference between *defined* state (what you declared in config) and *detected* state (what's actually running). Zero drift means perfect alignment. |
| **Docker container** | A lightweight, isolated process packaged with its dependencies. Containers share the host kernel but have their own filesystem and network namespace. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:09 PM EST.*
