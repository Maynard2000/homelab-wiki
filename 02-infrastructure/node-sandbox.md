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
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web service |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | Native, auth-gated |
| Docker | — | Native, enabled |

The Nginx container (`nginx_sandbox`) runs `nginx:alpine` with host port 8088 mapped to container port 80, restart policy `unless-stopped`. The EE Kanban static web server uses `python3 -m http.server 8088` from `/srv/ee-workspace/web`, managed by a systemd unit (`ee-kanban-web.service`) with `Restart=always`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`:

- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (`guest ok = no`)
- **Masks:** file `0664`, directory `0775`
- **Force user:** `maynard`

### Docker & Overlayroot Interaction

Because the root is read-only, enabling services requires writing inside the persistent base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures systemd unit symlinks survive across reboots. The `setup_sandbox_ssd.yml` playbook uses the same technique to persist the `/mnt/ssd` fstab entry.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot (120s timeout) |
| 3 | `setup_sandbox_ssd.yml` | Format ext4, mount, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd in base, start services |
| 5 | `sandbox_nginx.yml` | Pull `nginx:alpine`, run container, verify HTTP 200 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba, deploy Kanban web unit |

### Verification

The `sandbox_nginx.yml` playbook includes a post-deploy health check: it polls `http://{{ ansible_host }}:8088` from localhost with 10 retries at 2-second intervals, expecting HTTP 200. The `docker compose up -d` command in `enable_sandbox_services.yml` launches the EE Kanban stack from `/mnt/ssd/ee-kanban`.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the profile's service list (they are managed ad-hoc via playbooks rather than declared in the inventory).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem; data is lost on reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection |
| **USB quirk** | A kernel flag that overrides default USB device behavior to fix enumeration or compatibility issues |
| **fstab** | Filesystem table (`/etc/fstab`) — lists mounts to apply at boot |
| **systemd** | The init system and service manager for modern Linux distributions |
| **Samba (smbd)** | A service providing file sharing over the SMB/CIFS protocol, compatible with Windows |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file |
| **Drift** | The difference between declared (defined) state and observed (detected) state in infrastructure |
| **Ansible playbook** | A YAML file defining automation tasks and configurations applied to target hosts |
| **overlayroot-chroot** | A command that enters the persistent base image's root, allowing writes that survive reboots |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:05 AM EST.*
