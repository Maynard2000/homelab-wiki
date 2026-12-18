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
| `setup_sandbox_ssd.yml` | Format USB SSD, persist fstab |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk, reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | systemd, auth: `maynard` |
| Docker | — | systemd, enabled via overlay |

> **Note:** Both Nginx and EE Kanban bind host port **8088** — they cannot run simultaneously. The Nginx container (`nginx_sandbox`) uses `restart_policy: unless-stopped`. The Kanban web service runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`.

### Samba Share

The `ee-workspace` share is configured in `/etc/samba/smb.conf` via Ansible `blockinfile`:

- **Path:** `/srv/ee-workspace`
- **Access:** authenticated only (`guest ok = no`), user `maynard`
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

### Docker & Service Persistence

Because the root is read-only, enabling services requires writing into the **base image** via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This ensures services survive reboots even though the overlay itself is ephemeral. The `enable_sandbox_services.yml` playbook also starts the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads `overlayroot` hook → mounts tmpfs overlay on root
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`
4. **Services** start: Docker, smbd, ee-kanban-web

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot (120s timeout) |
| 3 | `setup_sandbox_ssd.yml` | Format ext4, mount, persist fstab in base image |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd via chroot, start compose |
| 5 | `sandbox_nginx.yml` | Pull `nginx:alpine`, bind 8088→80, verify HTTP 200 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Samba share + static web on 8088 |

### Updating the Base OS

To patch the immutable base image:

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, apply patches
ansible-playbook sandbox-immutable.yml  # re-enables tmpfs overlay
```

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services: defined: []`), meaning service management is handled entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel early in boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — non-volatile flash storage with no moving parts. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the Linux file defining how disk partitions are mounted at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **smbd** | The Samba daemon that provides file and print sharing over the SMB/CIFS protocol. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — a network file-sharing protocol. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **drift** | The difference between declared (defined) configuration and observed (detected) reality on a node. |
| **Ansible playbook** | A YAML file defining ordered tasks to configure remote hosts. |
| **blockinfile** | An Ansible module that inserts or manages a block of text in a file between markers. |
| **overlayroot-chroot** | A command that enters the base (read-only) image's environment, allowing persistent

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:00 AM EST.*
