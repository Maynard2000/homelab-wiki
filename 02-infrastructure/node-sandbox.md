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
| `setup_sandbox_ssd.yml` | Format & persist USB SSD mount |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, then rebuilds the initramfs via `update-initramfs -u` so the overlay hook activates at boot.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot`.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and reboots to apply.

### Services & Ports

| Service | Port | Method |
|---|---|---|
| Nginx (Docker) | 8088 | `nginx:alpine` container |
| EE Kanban Web | 8088 | `python3 -m http.server` |
| Samba (`smbd`) | 445 | Native, via `overlayroot-chroot` |
| Docker | — | Native, via `overlayroot-chroot` |

The Nginx container (`sandbox_nginx.yml`) runs `nginx:alpine` with port mapping `8088:80`, restart policy `unless-stopped`, and includes a health-check loop that polls `http://{{ ansible_host }}:8088` until HTTP 200.

The EE Kanban deployment (`deploy_ee_kanban_sandbox.yml`) configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and creates a systemd unit `ee-kanban-web.service` that serves static HTML from `/srv/ee-workspace/web` on port 8088 via Python's built-in HTTP server.

### Working Inside the Immutable Root

Because the root filesystem resets on reboot, persistent service enablement requires `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes systemd symlinks into the base image so services survive reboots. The `enable_sandbox_services.yml` playbook also starts Docker and Samba immediately and launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on read-only SD card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` → ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services (Docker, smbd, ee-kanban-web).

### Ansible Execution Order

For a fresh sandbox build, run playbooks in this sequence:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `sandbox-immutable.yml` — overlayroot + reboot
3. `setup_sandbox_ssd.yml` — format & mount SSD
4. `enable_sandbox_services.yml` — Docker, Samba, Kanban compose
5. `sandbox_nginx.yml` — Nginx container (optional)
6. `deploy_ee_kanban_sandbox.yml` — Samba share + web server

### Drift Status

The node YAML confirms **zero drift**: all three roles are both defined and detected, status is `active` across all states, and no services are defined in the inventory (services are managed entirely through playbooks rather than inventory declarations).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay (tmpfs or disk) on top of a read-only root filesystem, making the base image immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory by the kernel at boot to prepare the real root filesystem. Overlayroot hooks in here. |
| **ext4** | Fourth extended filesystem for Linux. A standard, journaled filesystem for disks and SSDs. |
| **nodiscard** | An ext4 format option that disables TRIM/discard commands — useful over USB where TRIM is unreliable. |
| **USB quirk** | A kernel parameter that forces specific USB devices into a known-good mode, bypassing faulty auto-detection. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **Samba (smbd)** | A free reimplementation of SMB/CIFS networking protocols, allowing Linux to share files with Windows and other systems. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Manages boot sequence and running services. |
| **Ansible playbook** | A YAML file defining automation tasks. Playbooks are idempotent — safe to re-run without side effects. |
| **overlayroot-chroot** | A command that enters the read-only base image's filesystem namespace, allowing writes to persist across reboots (e.g., enabling services). |
| **Drift** | The difference between defined intent (what you declared) and detected reality (

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:06 PM EST.*
