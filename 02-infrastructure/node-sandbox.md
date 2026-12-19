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

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 → 80 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | 445 | Native, auth for `maynard` |
| Docker | — | Native, container runtime |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time; they serve different purposes and are deployed via separate playbooks.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`:

- **Share name:** `ee-workspace`
- **Access:** user `maynard` only (guest access disabled)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`
- **Force user:** `maynard`

### Docker & Overlayroot Interaction

Because the root filesystem is read-only, systemd services must be enabled *inside* the persistent base image using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook handles this:

```
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures Docker and Samba survive reboots by writing their enablement symlinks into the persistent layer, not the ephemeral overlay.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Commands

| Action | Command |
|---|---|
| Apply immutable root | `ansible-playbook sandbox-immutable.yml` |
| Patch base OS | `ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled` |
| Format & mount SSD | `ansible-playbook setup_sandbox_ssd.yml` |
| Fix USB enumeration | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Enable services persistently | `ansible-playbook enable_sandbox_services.yml` |
| Deploy Nginx container | `ansible-playbook sandbox_nginx.yml` |
| Deploy Kanban + Samba | `ansible-playbook deploy_ee_kanban_sandbox.yml` |

### systemd Units

The EE Kanban web server runs as a dedicated systemd unit (`ee-kanban-web.service`):

- **ExecStart:** `/usr/bin/python3 -m http.server 8088`
- **WorkingDirectory:** `/srv/ee-workspace/web`
- **User:** `maynard`
- **Restart policy:** `always`
- **WantedBy:** `multi-user.target`

The playbook uses a handler to reload systemd and restart the service after deployment.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning container and Samba services are managed at the playbook level rather than tracked in the infrastructure profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code changes. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents are lost on reboot. Used here as the writable overlay layer. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay (tmpfs or disk) on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot, before the real root filesystem is mounted. Overlayroot hooks in here. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, which is appropriate for USB-attached SSDs where TRIM may not be reliably supported. |
| **USB quirk** | A kernel-level workaround applied to specific USB device IDs to fix enumeration or compatibility issues. Here, `174c:55aa:u` forces the ASMedia bridge into a known-good mode. |
| **fstab** | Filesystem table (`/etc/fstab`) — a configuration file listing filesystems to mount at boot. |
| **Samba / smbd** | Samba is an open-source implementation of SMB/CIFS networking protocols, allowing Linux machines to share files with Windows, macOS, and other Linux systems. `smbd` is the daemon that handles file sharing. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols originally from Windows, widely supported cross-platform. |
| **systemd** | The default init system and service manager on most modern Linux distributions. Man

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:24 AM EST.*
