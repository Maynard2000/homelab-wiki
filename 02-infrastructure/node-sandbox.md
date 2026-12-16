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
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to cmdline.txt |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time, or they must be differentiated by port mapping.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`:

- **Share name:** `ee-workspace`
- **Access:** user `maynard` only (guest access disabled)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`
- **Force user:** `maynard`

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts Docker and launches an `ee-kanban` container via `docker compose up -d` from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped`.

### Overlayroot-Chroot Pattern

Because the root filesystem is read-only, enabling services and persisting fstab entries requires writing through `overlayroot-chroot`. This pattern appears in both `setup_sandbox_ssd.yml` and `enable_sandbox_services.yml`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes into the persistent base image rather than the ephemeral overlay, so changes survive across overlay resets.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via overlayroot-chroot) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot (120s timeout) |
| 3 | `setup_sandbox_ssd.yml` | Format ext4, mount, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable Docker & Samba via chroot, start ee-kanban |
| 5 | `sandbox_nginx.yml` | Deploy Nginx container, verify HTTP 200 on 8088 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba share, create web service unit |

### Systemd Units

The `ee-kanban-web.service` unit runs a Python HTTP server on port 8088 from `/srv/ee-workspace/web` under user `maynard` with `Restart=always`. It is enabled via `daemon_reload` and started by the deploy playbook's handler.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are currently defined in the profile's service list, indicating service registration is managed at the playbook level rather than the profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot or power loss. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, so changes reset on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux filesystem journaling format. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, helping maintain performance. Disabled here (`nodiscard`) because USB-connected SSDs may not support it reliably. |
| **USB quirk** | A kernel flag that works around hardware-specific bugs in USB device enumeration or behavior. |
| **fstab** | Filesystem table (`/etc/fstab`) — a config file listing which storage devices to mount and where, at boot. |
| **Samba / smbd** | A service that lets Linux share files over SMB/CIFS protocol, compatible with Windows, macOS, and Linux clients. |
| **systemd** | The init system and service manager on modern Linux — responsible for starting, stopping, and managing daemons. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state).

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:20 AM EST.*
