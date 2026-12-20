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
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd |
| Docker | — | systemd |

The Nginx container runs `nginx:alpine`, maps host port `8088` to container port `80`, and uses `restart_policy: unless-stopped`. The EE Kanban web service is a lightweight Python `http.server` serving static HTML from `/srv/ee-workspace/web`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent configuration changes must be written into the **base image** using `overlayroot-chroot`. The `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` playbooks both use this pattern:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This ensures systemd unit symlinks and fstab entries survive the next reboot.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Docker** and **smbd** start as enabled services.
5. **ee-kanban-web** starts the Python HTTP server on port 8088.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format ext4, mount, persist fstab in base |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd in base, start them |
| 5 | `sandbox_nginx.yml` | Pull & run Nginx container on 8088 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba, deploy Kanban web |

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active` in all dimensions (defined, detected, future). No services are formally registered in the node YAML's service list; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, enabling immutability. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root before systemd starts. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that overrides default USB device behavior to fix enumeration or compatibility issues. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba (smbd)** | A service that provides file sharing over the SMB/CIFS protocol, commonly used for Windows-compatible network shares. |
| **Nginx** | A high-performance web server and reverse proxy, often run in lightweight containers. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |
| **fstab** | Filesystem Table — a configuration file listing devices and mount points to be mounted at boot. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment. |
| **overlayroot-chroot** | A command that enters the persistent base image's root filesystem, allowing edits that survive reboot. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:48 PM EST.*
