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
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, started & enabled |

The Nginx container maps host port `8088` to container port `80` with an `unless-stopped` restart policy. The EE Kanban web service runs a Python `http.server` on port `8088` from `/srv/ee-workspace/web`. Both services share port 8088, so only one should be active at a time.

### Samba Share

The `ee-workspace` share is configured in `/etc/samba/smb.conf` via an Ansible-managed block:

- **Path:** `/srv/ee-workspace`
- **Access:** authenticated only (`guest ok = no`), user `maynard`
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

### Working Inside an Immutable Root

Because the root filesystem resets on reboot, services that must persist across reboots require special handling. The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to write systemd enablement into the **base image** rather than the ephemeral overlay:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

The same technique is used in `setup_sandbox_ssd.yml` to persist the SSD fstab entry into the base image's `/etc/fstab`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted in base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, and any custom units like `ee-kanban-web`.

### Playbook Execution Order

When provisioning a fresh sandbox, run playbooks in this sequence:

1. `fix_sandbox_usb_quirk.yml` — patches `cmdline.txt`, reboots
2. `sandbox-immutable.yml` — installs overlayroot, rebuilds initramfs, reboots
3. `setup_sandbox_ssd.yml` — formats SSD, mounts, persists fstab via `overlayroot-chroot`
4. `enable_sandbox_services.yml` — enables Docker & Samba in base image
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploy workload

### Key systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web` | `/etc/systemd/system/ee-kanban-web.service` | `deploy_ee_kanban_sandbox.yml` |
| `docker` | system default | `enable_sandbox_services.yml` |
| `smbd` | system default | `enable_sandbox_services.yml` |

The `ee-kanban-web` unit runs as user `maynard`, executes `/usr/bin/python3 -m http.server 8088` from the workspace web directory, and is configured with `Restart=always` for resilience.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | Temporary file system — a filesystem that lives in RAM, offering fast reads/writes but losing all data on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay (tmpfs or block device) on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot that contains drivers and hooks needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which blocks are no longer in use so it can internally clean them. `nodiscard` disables this, often used over USB where TRIM is unreliable. |
| **USB quirk** | A kernel flag that forces a specific driver behavior for a USB device (identified by vendor:product ID), often to work around enumeration or protocol issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot, their mount points, and options. |
| **systemd** | The default init system and service manager on modern Linux distributions; manages boot process, services, and mounts. |
| **Samba / smbd** | Samba is a free reimplementation of SMB/CIFS networking protocols, allowing Linux to share files with Windows and other systems. `smbd` is the daemon that handles file sharing. |
| **Docker** | A platform for running applications in isolated containers — lightweight, portable environments that share the host kernel. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:41 PM EST.*
