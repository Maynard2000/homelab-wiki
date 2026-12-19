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
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, authenticated share |
| Docker | — | Native, enabled via overlayroot-chroot |

The Nginx container maps host port `8088` to container port `80` with an `unless-stopped` restart policy. The EE Kanban web service runs a static Python HTTP server on the same port from `/srv/ee-workspace/web`, managed by a dedicated systemd unit (`ee-kanban-web.service`).

The Samba share `[ee-workspace]` exposes `/srv/ee-workspace` with authenticated access restricted to user `maynard`, using `force user = maynard` and group-writable masks (`0664`/`0775`).

### Enabling Services on an Immutable Root

Because the root filesystem resets on reboot, enabling services requires writing into the **base image** via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures the systemd symlinks persist across reboots. The `enable_sandbox_services.yml` playbook handles this, then starts the services in the live overlay.

---

## Deployment & Wiring

### Boot-Time Wiring

1. **Kernel cmdline** (`/boot/firmware/cmdline.txt`): The `usb-storage.quirks=174c:55aa:u` flag is prepended by `fix_sandbox_usb_quirk.yml`, which uses a regex replace to idempotently insert the quirk, then reboots with a 120-second timeout.
2. **Initramfs**: `sandbox-immutable.yml` runs `update-initramfs -u` after writing `/etc/overlayroot.conf`, ensuring the overlayroot hook activates early in boot.
3. **fstab**: `setup_sandbox_ssd.yml` persists the SSD mount entry (`LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2`) inside the base image via `overlayroot-chroot`.

### Systemd Units

The `ee-kanban-web.service` unit is deployed by `deploy_ee_kanban_sandbox.yml`:

- **User**: `maynard`
- **WorkingDirectory**: `/srv/ee-workspace/web`
- **ExecStart**: `/usr/bin/python3 -m http.server 8088`
- **Restart**: `always`
- **WantedBy**: `multi-user.target`

A handler reloads systemd and restarts the unit on change.

### Playbook Execution Order

For a fresh sandbox build, the logical sequence is:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `setup_sandbox_ssd.yml` — format, mount, persist fstab
3. `sandbox-immutable.yml` — overlayroot config + initramfs rebuild
4. `enable_sandbox_services.yml` — Docker & Samba enabled in base image
5. `sandbox_nginx.yml` — Nginx container on port 8088
6. `deploy_ee_kanban_sandbox.yml` — Samba share + Kanban web service

### Drift Status

The node YAML confirms **zero drift**: all three roles are both defined and detected, status is `active` across defined/detected/future states, and no models are loaded. The node is fully converged with its declared intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, enabling immutability. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, helping maintain performance. |
| **USB quirk** | A kernel flag that works around hardware-specific bugs or enumeration issues with USB devices. |
| **fstab** | Filesystem Table — `/etc/fstab` lists mounts to apply at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba (smbd)** | A service that implements SMB/CIFS protocol, allowing Linux machines to share files with Windows and other systems. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect convergence. |
| **Ansible playbook** | A YAML file defining ordered tasks to configure or deploy software on target hosts. |
| **overlayroot-chroot** | A command that enters the *base* (read-only) filesystem image, allowing persistent changes that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:54 AM EST.*
