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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | `8088` | Docker container |
| EE Kanban web | `8088` | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, share `ee-workspace` |
| Docker | — | Native, compose-managed |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` only (`guest ok = no`, `force user = maynard`). The Kanban web server runs as a systemd unit (`ee-kanban-web.service`) serving static HTML from `/srv/ee-workspace/web` on port `8088`.

### Docker on an Immutable Root

Because the root filesystem resets on reboot, Docker and Samba must be enabled **inside the persistent base image** using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook runs:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the systemd symlinks into the read-only base layer so services auto-start after every reboot. Without this step, services would need re-enabling on each boot.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** starts enabled services (Docker, smbd) from the base image symlinks.
4. **fstab** mounts `LABEL=ee-ssd` at `/mnt/ssd` with `noatime,nofail`.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format SSD, mount, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd in base, start compose |
| 5 | `sandbox_nginx.yml` | Pull `nginx:alpine`, map `8088:80` |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba, deploy Kanban web unit |

### Nginx Container Details

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container named `nginx_sandbox` with restart policy `unless-stopped`. It maps host port `8088` to container port `80` and includes a verification step that polls `http://<host>:8088` until HTTP 200 is returned (10 retries, 2-second delay).

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles are detected, status is `active`, and no loaded models are present. This node is purely a staging/testing platform, not an inference or production workload host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile — data vanishes on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **USB quirk** | A kernel parameter that forces special handling of a specific USB device to work around enumeration or protocol issues. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard commands, often needed over USB bridges. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software providing file-sharing (SMB/CIFS protocol) so Linux can serve files to Windows/Mac clients. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment. |
| **overlayroot-chroot** | A command that enters the persistent base image's chroot environment, allowing writes that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:20 PM EST.*
