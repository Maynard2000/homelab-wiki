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
| `deploy_ee_kanban_sandbox.yml` | Samba share & Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | Native service |
| Docker | — | Native service |

> **Note:** Port 8088 is shared between the Nginx container and the EE Kanban static web server. Only one can bind at a time; the active workload depends on which is running.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** User `maynard` only (guest access disabled)
- **Permissions:** `0664` file / `0775` directory masks

### Docker Workloads

The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to persistently enable Docker and Samba inside the immutable rootfs, then starts them immediately. It also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped`, mapping host port 8088 to container port 80. It includes a health-check loop that polls the endpoint until HTTP 200 is returned.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `/etc/systemd/system/` | `network.target` |
| `docker.service` | System default | Enabled via overlayroot-chroot |
| `smbd.service` | System default | Enabled via overlayroot-chroot |

The `ee-kanban-web.service` runs `/usr/bin/python3 -m http.server 8088` from `/srv/ee-workspace/web` as user `maynard`, with `Restart=always`.

### Applying Changes

Because the root is immutable, persistent configuration changes require `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes into the base image layer so the change survives reboots. Without this step, any `systemctl enable` or `/etc/fstab` edit is lost on restart.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are currently defined in the profile's service list, meaning service registration is managed entirely through playbooks rather than the central inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Data is lost on reboot, making it fast but ephemeral. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, enabling immutability. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem, a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device, often to fix enumeration or compatibility issues. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **Samba (smbd)** | A service that provides file sharing over SMB/CIFS protocol, allowing Linux machines to share files with Windows, macOS, and other Linux systems. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML configuration file. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **drift** | The difference between the desired (defined) state and the actual (detected) state of a node. Zero drift means everything matches. |
| **overlayroot-chroot** | A command that enters the base (read-only) filesystem layer, allowing persistent edits that survive reboots. |
| **fstab** | `/etc/fstab` — a system file listing disk partitions and mount points to be mounted at boot. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:17 PM EST.*
