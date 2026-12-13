# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI sandbox environment. Its defining architectural characteristic is an **immutable root filesystem** — all changes to the base OS are ephemeral and reset on reboot. This makes it ideal for testing Ansible playbooks, validating container deployments, and experimenting with services without risking permanent configuration drift.

The node runs **overlayroot** in tmpfs mode (`tmpfs:size=1536m`), meaning the root filesystem is a RAM-backed overlay on top of a read-only base image. Persistent data lives on an externally attached USB SSD mounted at `/mnt/ssd`. This separation of ephemeral OS state from persistent storage is the core design principle.

### Roles

| Role | Description |
|------|-------------|
| `staging-worker` | Pre-production testing target |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable OS environment |

The node is registered, active, and shows **zero drift** between defined and detected state. No LLM models are loaded — this is not an inference node.

---

## Configuration & Components

### Immutable Root Filesystem

The `sandbox-immutable.yml` playbook installs the `overlayroot` package and writes `/etc/overlayroot.conf`:

```ini
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After configuration, `update-initramfs -u` rebuilds the initramfs so the overlayroot hook activates at boot. To update the base OS, you must temporarily disable the overlay (`-e overlay_mode=disabled`), reboot, apply patches, then re-enable.

### USB SSD Storage

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles formatting, mounting, and persisting the fstab entry inside the read-only rootfs via `overlayroot-chroot`. Mount options are `defaults,noatime,nofail` to avoid unnecessary wear and prevent boot hangs if the drive is absent.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and reboots. This forces the UAS (USB Attached SCSI) driver to fall back to standard usb-storage for the ASMedia bridge, resolving enumeration or stability issues with the SSD enclosure.

### Service Persistence on Read-Only Root

Because the root filesystem resets on reboot, services that must survive across boots are enabled inside the overlay using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the systemd symlinks into the persistent base image layer so they are present after each reboot.

### Samba & Kanban Web Deployment

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard`, no guest access) and deploys a static web server for Kanban HTML via a systemd unit (`ee-kanban-web.service`) running `python3 -m http.server` on port **8088**.

### Nginx Container

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container mapped to host port **8088** (container port 80), with a health-check loop that polls until HTTP 200 is returned. Docker is installed, the `maynard` user is added to the `docker` group, and the container uses `restart: unless-stopped`.

---

## Deployment & Wiring

### Playbook Execution Order

| Order | Playbook | Purpose |
|-------|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | Kernel USB quirk + reboot |
| 2 | `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| 3 | `sandbox-immutable.yml` | Enable overlayroot |
| 4 | `enable_sandbox_services.yml` | Persist docker/smbd |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba + Kanban web |
| 6 | `sandbox_nginx.yml` | Nginx container |

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| ee-kanban-web | 8088 | HTTP |
| nginx_sandbox | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

- **`ee-kanban-web.service`** — runs as user `maynard`, working directory `/srv/ee-workspace/web`, `Restart=always`, enabled via `multi-user.target`.
- **`docker.service`** and **`smbd.service`** — enabled persistently via `overlayroot-chroot`.

### Key Operational Notes

- All playbooks target `hosts: sandbox` with `become: true`.
- The `overlayroot-chroot` pattern is essential for any persistent change to the base image (fstab entries, systemd enables).
- The node has no defined services in its profile YAML — services are deployed ad-hoc via playbooks rather than declared in the inventory, keeping the node profile clean and drift-free.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Debian/Ubuntu mechanism that mounts a read-only root filesystem with a writable RAM overlay on top; changes vanish on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM). Data is lost on power-off or reboot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem (e.g., mounting drivers, hooks). |
| **UAS** | USB Attached SCSI — a protocol allowing faster USB storage transfers. Quirks can force fallback to older usb-storage for compatibility. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem, widely used for SSDs and USB drives. |
| **fstab** | Filesystem Table (`/etc/fstab`) — declares which storage devices mount where at boot. |
| **SMB / Samba** | Server Message Block protocol / Samba implementation — enables file sharing between Linux and other OSes over the network. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **drift** | Divergence between declared configuration (defined state) and actual machine state (detected state). Zero drift = perfect alignment. |
| **overlayroot-chroot** | A command that enters the persistent base image layer (bypassing the active overlay) to make changes that survive reboots. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:57 AM EST.*
