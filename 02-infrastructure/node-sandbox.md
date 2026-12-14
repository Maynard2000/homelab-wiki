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
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd |
| Docker | — | systemd |

The Nginx container runs `nginx:alpine`, mapping host port **8088** to container port 80 with `restart_policy: unless-stopped`. The EE Kanban static web server uses `python3 -m http.server 8088` served from `/srv/ee-workspace/web`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`.

### Immutable Rootfs Workaround

Because the root resets on reboot, services that must persist are enabled **inside the overlay's chroot** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the systemd symlinks into the base image layer so they survive across reboots. The same technique is used to persist the `/etc/fstab` entry for the SSD mount.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `LABEL=ee-ssd` from `/etc/fstab`.
4. **Services** start: Docker, Samba, and `ee-kanban-web`.

### Key systemd Unit: `ee-kanban-web`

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

### Playbook Execution Order

For a fresh sandbox build, run in sequence:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `sandbox-immutable.yml` — overlayroot + initramfs rebuild
3. `setup_sandbox_ssd.yml` — format, mount, persist fstab
4. `enable_sandbox_services.yml` — Docker & Samba via chroot
5. `sandbox_nginx.yml` — Nginx container on port 8088
6. `deploy_ee_kanban_sandbox.yml` — Samba share + Kanban web

### Drift Status

The node's `profile_infra.yaml` reports **drift: none** — all defined roles match detected reality. No services are formally registered in the profile's service list (`defined: []`), meaning service state is managed entirely through playbooks rather than the profile manifest.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the base OS immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root before systemd starts. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard commands, useful over USB where TRIM is unreliable. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or protocol bugs. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **Samba (smbd)** | A service that implements the SMB/CIFS protocol, allowing Linux machines to share files with Windows and other systems. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **chroot** | Change root — temporarily changing the apparent root directory for a process; here used to write into the base image layer. |
| **drift** | The difference between *defined* intent (what you declared) and *detected* reality (what the machine actually has). Zero drift = perfect alignment. |
| **systemd unit** | A configuration file that tells systemd how to start, stop, or manage a service, socket, timer, or other system object. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:30 PM EST.*
