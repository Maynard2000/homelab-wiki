# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Overlayroot Configuration

The playbook `sandbox-immutable.yml` writes `/etc/overlayroot.conf` with:

```
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After writing the config, it runs `update-initramfs -u` to ensure the overlay hook is baked into the initramfs. The `overlayroot-chroot` command is used in subsequent playbooks to make persistent changes to the base image (e.g., fstab entries, systemd unit enables).

### SSD Setup

The `setup_sandbox_ssd.yml` playbook performs three key steps:

1. **Formats** `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` option.
2. **Mounts** it at `/mnt/ssd` with `defaults,noatime,nofail`.
3. **Persists** the fstab entry inside the read-only base via `overlayroot-chroot`, ensuring the mount survives reboots.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex-safe replace, then triggers a reboot with a 120-second timeout. This forces the kernel to use the `u` (unbound) driver path for the ASMedia bridge, resolving enumeration failures.

### Services & Workloads

Once services are enabled, the sandbox runs:

- **Docker** — container runtime for workloads like Nginx
- **Samba (smbd)** — authenticated file share for the `maynard` user, serving `/srv/ee-workspace`
- **EE Kanban Web** — a Python `http.server` on port **8088**, managed as a systemd unit (`ee-kanban-web.service`)
- **Nginx (containerized)** — `nginx:alpine` also mapped to host port **8088** via Docker (note: this conflicts with the Kanban web server; only one can bind at a time)

---

## Deployment & Wiring

### Port Map

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |
| Samba | 445 | SMB |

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

Docker and Samba are enabled inside the overlayroot base image using `overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'`, ensuring they start on every boot despite the ephemeral root.

### Samba Share Configuration

The `deploy_ee_kanban_sandbox.yml` playbook appends a managed block to `/etc/samba/smb.conf`:

```ini
[ee-workspace]
   path = /srv/ee-workspace
   browseable = yes
   writable = yes
   guest ok = no
   valid users = maynard
   force user = maynard
   create mask = 0664
   directory mask = 0775
```

### Deployment Order

When provisioning from scratch, run playbooks in this sequence:

1. `fix_sandbox_usb_quirk.yml` — reboot required
2. `sandbox-immutable.yml` — reboot required
3. `setup_sandbox_ssd.yml` — format and mount SSD
4. `enable_sandbox_services.yml` — enable Docker & Samba
5. `deploy_ee_kanban_sandbox.yml` — deploy Kanban workspace
6. `sandbox_nginx.yml` — deploy Nginx container (if needed)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device, often to work around enumeration or driver bugs. |
| **SMB / smbd** | Server Message Block — a network file-sharing protocol; `smbd` is the Samba daemon that serves files over SMB. |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **systemd** | The default init system

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:32 PM EST.*
