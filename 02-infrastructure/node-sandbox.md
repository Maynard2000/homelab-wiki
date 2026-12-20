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
| Nginx (`nginx:alpine`) | `8088` | Docker container |
| EE Kanban web | `8088` | systemd + Python |
| Samba (`smbd`) | — | Native service |
| Docker | — | Native service |

### Samba Share: ee-workspace

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`. Key settings:

- **Valid user:** `maynard` only (guest access disabled)
- **Force user:** `maynard`
- **Permissions:** `0664` file / `0775` directory masks
- **Path:** `/srv/ee-workspace`

### EE Kanban Web Server

A systemd unit (`ee-kanban-web.service`) runs a static Python HTTP server on port `8088`, serving from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always` for resilience.

### Nginx Container

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` Docker container named `nginx_sandbox`, mapping host port `8088` to container port `80`. It includes a verification step that polls the endpoint until HTTP 200 is returned (up to 10 retries, 2-second delay).

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on read-only base
2. **Kernel** applies USB quirk from `cmdline.txt` → ASMedia SSD enumerates reliably
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`
4. **Services** start: Docker, Samba, EE Kanban web

### Persisting Changes to the Base Image

Because the root is ephemeral, service enablement and fstab entries must be written into the *base* image using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This is how `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` ensure Docker, Samba, and the SSD mount survive reboots.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then triggers a reboot with a 120-second timeout.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports:

- **Defined status:** active
- **Detected status:** active
- **Drift:** none
- **Loaded models:** none (no LLM inference on this node)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — persistent flash storage with no moving parts. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the system file listing filesystems to mount at boot. |
| **systemd** | The init system and service manager used by modern Linux distributions. |
| **Samba / smbd** | Software providing file-sharing services (SMB/CIFS protocol) to other machines on the network. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |
| **drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment. |
| **Ansible playbook** | A YAML file defining ordered tasks to configure or deploy software on target hosts. |
| **kernel quirk** | A flag passed to the Linux kernel to work around hardware-specific bugs or enumeration issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:12 AM EST.*
