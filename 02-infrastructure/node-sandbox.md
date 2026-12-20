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

**Overlayroot** (`sandbox-immutable.yml`): The playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the hook activates at boot. The config file includes a comment documenting the disable-patch-re-enable workflow.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. Creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot` — a chroot into the underlying read-only root so changes survive reboots.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots with a 120-second timeout.

**Service Enablement** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` alone won't persist. This playbook uses `overlayroot-chroot` to enable `docker.service` and `smbd.service` inside the base image, then starts them in the live overlay. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | Native service |
| Docker | — | Native service |

The Nginx container (`nginx:alpine`) maps host port 8088 to container port 80 with `restart_policy: unless-stopped`. The EE Kanban web service runs `python3 -m http.server 8088` from `/srv/ee-workspace/web` as user `maynard`, managed by a systemd unit with `Restart=always`.

The Samba share `[ee-workspace]` exposes `/srv/ee-workspace` with authenticated access restricted to user `maynard`, using `force user = maynard` and masks `0664`/`0775`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card root.
2. **Kernel** reads `/boot/firmware/cmdline.txt`, applying the USB storage quirk for the ASMedia bridge.
3. **systemd** mounts `/mnt/ssd` from the persisted fstab entry (`LABEL=ee-ssd`).
4. **Services** start: Docker, Samba, and `ee-kanban-web` are enabled in the base image and launch automatically.

### Ansible Execution Order

When provisioning from scratch, run playbooks in this sequence:

1. `fix_sandbox_usb_quirk.yml` — apply USB quirk (triggers reboot)
2. `sandbox-immutable.yml` — install overlayroot (triggers reboot)
3. `setup_sandbox_ssd.yml` — format and mount SSD
4. `enable_sandbox_services.yml` — enable Docker & Samba
5. `sandbox_nginx.yml` — deploy Nginx container
6. `deploy_ee_kanban_sandbox.yml` — configure Samba share & Kanban web

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift**: all three defined roles are detected, status is `active`, and no services are defined in the profile (services are managed entirely through playbooks rather than the profile's service registry).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem that lives in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that prepares the real root filesystem before handing off to systemd. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use so they can be internally cleaned up. Disabled here (`nodiscard`) because USB-connected SSDs may not support it reliably. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **overlayroot-chroot** | A command that opens a chroot (isolated view) into the underlying read-only base image, allowing you to make persistent changes that survive reboots. |
| **Samba / smbd** | A service that lets Linux share files over the network using the SMB protocol (the same protocol Windows uses for file sharing). |
| **systemd** | The init system and service manager on modern Linux — it starts services at boot and manages their lifecycle. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a single YAML file. |
| **drift**

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:14 PM EST.*
