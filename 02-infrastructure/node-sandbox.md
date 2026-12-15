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
| `setup_sandbox_ssd.yml` | Format and persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Service Stack

The node runs Docker and Samba as core services. Because the root is read-only, these are enabled inside the overlay using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the systemd symlinks into the persistent base image so they survive reboots.

### Samba Share: `ee-workspace`

A Samba share is configured for authenticated file access:

| Setting | Value |
|---|---|
| Share name | `ee-workspace` |
| Path | `/srv/ee-workspace` |
| Valid user | `maynard` |
| Access | writable, no guest |

### EE Kanban Web Service

A static web server serves Kanban HTML from `/srv/ee-workspace/web` on **port 8088** via a systemd unit (`ee-kanban-web.service`). It runs `python3 -m http.server 8088` under user `maynard` with `Restart=always`.

### Nginx Container

A Dockerized Nginx (`nginx:alpine`) also binds **host port 8088 → container port 80** with restart policy `unless-stopped`. The user `maynard` is added to the `docker` group for socket access.

> **Note:** Both the Kanban web service and Nginx container target port 8088 — only one can bind at a time. The active deployment depends on which playbook was run last.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Nginx (Docker) | 8088 | HTTP |
| EE Kanban (systemd) | 8088 | HTTP |
| Samba (smbd) | 139/445 | SMB |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `network.target` |
| `docker.service` | upstream | enabled via overlay |
| `smbd.service` | upstream | enabled via overlay |

### Boot-Time Wiring

1. **Initramfs** loads the overlayroot hook (rebuilt via `update-initramfs -u`).
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` from `/etc/fstab` (persisted in base image).
4. **Services** start: Docker, Samba, and any enabled units.

### Playbook Execution Order

For a fresh sandbox build, run in sequence:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `setup_sandbox_ssd.yml` — format, mount, persist fstab
3. `sandbox-immutable.yml` — enable overlayroot + reboot
4. `enable_sandbox_services.yml` — Docker & Samba
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — web layer

### Drift Status

The node YAML reports **zero drift** — all defined roles match detected reality. No services are formally registered in the node profile (`services.defined: []`), meaning Docker containers and systemd units are managed outside the inventory's service-tracking layer.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — contents vanish on power loss or reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them. Disabled here (`nodiscard`) because USB enclosures often don't support it reliably. |
| **SMB / Samba** | Server Message Block — the network file-sharing protocol. Samba is the open-source Linux implementation. |
| **systemd** | The default init system and service manager on modern Linux. Manages boot sequence and running daemons via "units." |
| **Docker** | A platform for running applications in isolated containers using OS-level virtualization. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **drift** | The difference between what's *defined* (intended state) and what's *detected* (actual state) on a node. Zero drift = perfect alignment. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **kernel quirk** | A workaround flag passed to the kernel to fix hardware-specific bugs or enumeration issues with USB devices. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:09 PM EST.*
