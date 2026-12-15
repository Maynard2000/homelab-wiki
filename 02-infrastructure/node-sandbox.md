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
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native service |
| Docker | — | Native service |

The Nginx container maps host port `8088` → container port `80` with an `unless-stopped` restart policy. The EE Kanban web service runs a static Python HTTP server on the same port `8088`, serving from `/srv/ee-workspace/web`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured for user `maynard`:

- **Path:** `/srv/ee-workspace`
- **Access:** writable, no guest, `force user = maynard`
- **Masks:** `0664` file / `0775` directory

### Docker & Samba on an Immutable Root

Because the root filesystem resets on reboot, enabling services requires writing into the **base image** via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures the systemd unit symlinks persist in the read-only base layer. The same technique is used in `setup_sandbox_ssd.yml` to write the `/etc/fstab` entry for the SSD mount.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook → mounts tmpfs overlay on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `/etc/systemd/system/` | `network.target` |
| `docker.service` | system default | enabled via chroot |
| `smbd.service` | system default | enabled via chroot |

The `ee-kanban-web.service` runs as user `maynard`, executes `python3 -m http.server 8088` from `/srv/ee-workspace/web`, and is set to `Restart=always`.

### Playbook Execution Order

For initial provisioning, run in sequence:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `sandbox-immutable.yml` — overlayroot + initramfs rebuild
3. `setup_sandbox_ssd.yml` — format, mount, persist fstab
4. `enable_sandbox_services.yml` — Docker & Samba into base image
5. `sandbox_nginx.yml` — Nginx container on port 8088
6. `deploy_ee_kanban_sandbox.yml` — Samba share + Kanban web service

### Drift Status

The node reports **zero drift**: all three defined roles are detected, status is `active`, and no loaded models are present. The services list is intentionally empty in the profile YAML — services are managed at the playbook level rather than declared as persistent node-level services.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — non-volatile flash storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol bugs. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | A service that provides file sharing over the SMB/CIFS protocol, commonly used for cross-platform file access. |
| **Nginx** | A high-performance web server and reverse proxy, often run in lightweight containers. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected) in infrastructure state. |
| **Ansible playbook** | A YAML file defining a set of tasks to configure or deploy on target hosts. |
| **overlayroot-chroot** | A command that enters the persistent base image's filesystem (bypassing the ephemeral overlay) to make permanent changes. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:16 AM EST.*
