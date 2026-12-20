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

The sandbox runs containerised and native services:

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | `8088` | Docker container |
| EE Kanban web | `8088` | systemd (`python3 -m http.server`) |
| Docker | — | Native (enabled via overlayroot-chroot) |
| Samba (`smbd`) | — | Native (enabled via overlayroot-chroot) |

> **Note:** Both Nginx and EE Kanban web target port `8088`. They are not intended to run simultaneously — the Nginx container and the Kanban static server are alternative deployments for the same workspace.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** User `maynard` only (guest access disabled)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

### Docker & Service Persistence

Because the root filesystem is read-only, enabling services requires writing through `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the systemd symlinks into the persistent base image so services survive reboots.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, and `ee-kanban-web`.

### Key systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `/etc/systemd/system/` | `network.target` |
| `docker.service` | System default | Enabled via overlayroot-chroot |
| `smbd.service` | System default | Enabled via overlayroot-chroot |

The `ee-kanban-web.service` runs as user `maynard`, serves from `/srv/ee-workspace/web` on port `8088`, and is configured with `Restart=always`.

### Playbook Execution Order

For a fresh sandbox provisioning, run in this order:

1. `fix_sandbox_usb_quirk.yml` — apply USB quirk, reboot
2. `setup_sandbox_ssd.yml` — format and mount SSD
3. `sandbox-immutable.yml` — enable overlayroot, reboot
4. `enable_sandbox_services.yml` — persist Docker & Samba
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploy web service

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift**: all three defined roles are detected, status is `active`, and no loaded models are registered. The node is fully converged with its declared intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **DRIFT** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means perfect alignment. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount and where, at boot time. |
| **initramfs** | Initial RAM Filesystem — a small filesystem loaded into memory during early boot, before the real root is mounted. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative code (here, Ansible playbooks) rather than manual configuration. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, so changes vanish on reboot. |
| **overlayroot-chroot** | A command that lets you write into the *persistent base image* beneath the overlay — necessary for changes that must survive reboots. |
| **Samba / smbd** | A service that lets Linux share files over the network using the SMB protocol (the same protocol Windows uses for file sharing). |
| **systemd** | The init system and service manager on modern Linux — it starts, stops, and monitors background services. |
| **tmpfs** | Temporary Filesystem — a filesystem that lives in RAM. Fast, but all data is lost on power-off or reboot. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which data blocks are no longer in use. `nodiscard` disables this, which is appropriate for USB-attached SSDs that may not support it reliably. |
| **USB quirk** | A kernel parameter that forces specific behaviour for a particular USB device (identified by vendor:product ID), working around enumeration or driver issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:27 AM EST.*
