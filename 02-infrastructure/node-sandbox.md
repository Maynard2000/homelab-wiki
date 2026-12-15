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
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to kernel cmdline |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | Native, auth share |
| Docker | — | Native |

The Nginx container runs `nginx:alpine`, mapping host port 8088 to container port 80 with `restart_policy: unless-stopped`. The EE Kanban web service uses `python3 -m http.server 8088` serving from `/srv/ee-workspace/web`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Overlayroot-Chroot Pattern

Because the root is read-only, enabling services and persisting fstab entries requires the `overlayroot-chroot` wrapper. This executes commands inside the persistent base image rather than the ephemeral overlay:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This pattern is used in both `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` to write fstab entries and enable systemd units that survive reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `LABEL=ee-ssd` (fstab entry persisted in base image).
4. **Services** start: Docker, smbd, `ee-kanban-web`.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot (120s timeout) |
| 3 | `setup_sandbox_ssd.yml` | Format ext4, mount, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd via chroot, start ee-kanban |
| 5 | `sandbox_nginx.yml` | Install Docker, deploy Nginx container, verify HTTP 200 |

### Drift Status

The node reports **zero drift** — all defined roles match detected state. No services are formally defined in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative node registration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents exist only until reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, useful over USB where TRIM may be unreliable. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba / smbd** | Samba implements SMB/CIFS file sharing (the Windows file-sharing protocol). `smbd` is the daemon that serves shares. |
| **Ansible playbook** | A YAML file defining ordered tasks to configure remote machines declaratively. |
| **drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift means the system matches its specification. |
| **USB quirk** | A kernel parameter that forces specific USB device behavior (here, `:u` forces USB-bound mode for reliable enumeration). |
| **overlayroot-chroot** | A command that enters the persistent base image's chroot environment, allowing writes that survive reboots despite the overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:57 AM EST.*
