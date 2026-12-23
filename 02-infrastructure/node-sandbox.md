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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet been onboarded into the discovery pipeline.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerised Nginx reverse proxy |

### Overlayroot Configuration

The file `/etc/overlayroot.conf` is managed by `sandbox-immutable.yml`:

```
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After any change, `update-initramfs -u` rebuilds the initramfs so the overlay hook activates at boot. The playbook uses a `changed_when` guard to avoid unnecessary rebuilds during check mode.

### Working Inside a Read-Only Root

Because the root is read-only, systemd service enablement and fstab edits must be performed inside the **overlay chroot**. The `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` playbooks both use:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes into the persistent base image rather than the ephemeral overlay, ensuring changes survive across overlay resets.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Samba (`smbd`) | 445 | Native |
| Docker | — | Native |
| Nginx (`nginx_sandbox`) | 8088→80 | Container |
| EE Kanban Web | 8088 | systemd |

The Nginx container (`nginx:alpine`) is deployed via `community.docker.docker_container` with a restart policy of `unless-stopped`. The EE Kanban web service runs a Python `http.server` on port **8088** from `/srv/ee-workspace/web`, managed by the systemd unit `ee-kanban-web.service`.

> **Note:** Both Nginx and EE Kanban bind to port 8088. Only one can be active at a time; the operator should choose which to deploy.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Valid user:** `maynard`
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook → tmpfs overlay mounts on `/`.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted in base image) → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key Ports

| Port | Service | Protocol |
|---|---|---|
| 8088 | Nginx or Kanban web | HTTP |
| 445 | Samba | SMB |
| 22 | SSH | TCP |

### Systemd Units

The `ee-kanban-web.service` unit is deployed by `deploy_ee_kanban_sandbox.yml`:

```ini
[Unit]
Description=EE Kanban Static Web Server
After=network.target

[Service]
User=maynard
WorkingDirectory=/srv/ee-workspace/web
ExecStart=/usr/bin/python3 -m http.server 8088
Restart=always

[Install]
WantedBy=multi-user.target
```

### Deployment Order

When provisioning from scratch, run playbooks in this sequence:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `sandbox-immutable.yml` — overlayroot setup
3. `setup_sandbox_ssd.yml` — SSD format & mount
4. `enable_sandbox_services.yml` — Docker & Samba
5. `deploy_ee_kanban_sandbox.yml` or `sandbox_nginx.yml` — web layer

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root. |
| **TRIM** | A SATA/NVMe command that tells a SSD which data blocks are no longer in use, enabling garbage collection. |
| **SMB / Samba** | Server Message Block protocol; Samba is the open-source implementation for file sharing on Linux. |
| **drift** | A mismatch between the *defined* (desired) state and the *detected* (actual) state of a node. |
| **chroot** | Change root — temporarily altering the apparent root directory for a process, used here to write to the base image. |
| **fstab** | `/etc/fstab` — the system file that defines how disk partitions are mounted at boot. |
| **system

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:17 PM EST.*
