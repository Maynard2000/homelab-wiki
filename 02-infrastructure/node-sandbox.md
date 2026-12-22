# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

### Immutable Root via Overlayroot

The root filesystem runs in **tmpfs overlay mode** (`tmpfs:size=1536m`). A read-only base image sits on the SD card, and a writable RAM-backed overlay is layered on top at boot. Any writes — package installs, config edits, file creation — vanish on reboot. To update the base OS, you disable the overlay (`-e overlay_mode=disabled`), reboot, patch, then re-enable it. The `overlayroot` package installs a hook into the initramfs so the overlay is active from the earliest boot stage.

### Persistent Storage: USB SSD

Because the root is ephemeral, persistent data lives on an externally attached USB [SSD](/glossary#ssd):

| Component | Detail |
|---|---|
| Device | ASMedia `174c:55aa` |
| Filesystem | ext4, label `ee-ssd` |
| Mount point | `/mnt/ssd` |
| Mount options | `defaults,noatime,nofail` |

A USB storage quirk (`usb-storage.quirks=174c:55aa:u`) is applied via `/boot/firmware/cmdline.txt` to ensure reliable device enumeration. The `nodiscard` flag on the ext4 format avoids TRIM commands over USB.

### Roles

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed a discovery cycle.

---

## Configuration & Components

### Key Playbooks

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format and mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | `8088` | Docker container |
| EE Kanban web | `8088` | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | standard | systemd |
| Docker | — | systemd |

> **Note:** Both the Nginx container and the EE Kanban static web server target port `8088`. Only one can bind at a time; the other must be stopped or remapped.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only, no guest access
- **Masks:** `0664` (files), `0775` (directories)

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts Docker and launches an `ee-kanban` compose stack from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped`.

### Working Inside the Immutable Root

Because the root filesystem is read-only, persistent configuration changes (fstab entries, systemd enables) must be written into the base image using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes into the underlying SD card image so the change survives reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via the `LABEL=ee-ssd` fstab entry.
4. **Services** start: [Docker](/glossary#docker), Samba, and any enabled units.

### Applying the USB Quirk

The `fix_sandbox_usb_quirk.yml` playbook uses a regex replace to prepend `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt`, then triggers a reboot with a 120-second timeout.

### SSD Setup Flow

The `setup_sandbox_ssd.yml` playbook:

1. Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`.
2. Creates `/mnt/ssd` in the active overlay.
3. Mounts immediately via `ansible.posix.mount`.
4. Persists the fstab entry inside the base image using `overlayroot-chroot`.

### Re-enabling Services After Reboot

Since `systemctl enable` writes to the root filesystem, services must be enabled inside the persistent base image. The `enable_sandbox_services.yml` playbook handles this by running `overlayroot-chroot` to enable `docker` and `smbd`, then starting them in the live session.

### Drift & Remediation

With `drift: present` and `detected: unreachable`, the node needs to be brought online and a discovery pass run to reconcile defined roles against actual state. Once reachable, re-running the relevant playbooks will restore the intended configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary filesystem — a filesystem residing in RAM, cleared on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software providing file-sharing services (SMB/CIFS protocol) to other machines on the network. |
| **drift** | A divergence between the defined (desired) state and the detected (actual) state of a node. |
| **overlayroot-chroot** | A command that enters the underlying read-only base image so persistent changes can be made. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:43 PM EST.*
