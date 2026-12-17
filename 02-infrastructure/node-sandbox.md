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
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

The Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, authenticated for user `maynard` only, with `force user = maynard` and directory mask `0775`.

### Enabling Services on an Immutable Root

Because the root filesystem resets on reboot, enabling systemd services requires writing into the **base image** via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the symlinks into the persistent base layer so services survive reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** starts enabled services (Docker, smbd, ee-kanban-web).
4. **fstab** mounts `LABEL=ee-ssd` at `/mnt/ssd` with `nofail` (won't block boot if SSD absent).

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format SSD, mount, persist fstab in base image |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd via overlayroot-chroot |
| 5 | `sandbox_nginx.yml` | Pull `nginx:alpine`, run on port 8088 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba share, deploy Kanban web service |

### systemd Unit: ee-kanban-web

The Kanban static web server runs as a simple systemd unit:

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

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node YAML's service list, indicating they are managed ad-hoc via playbooks rather than tracked in the infrastructure profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **tmpfs** | Temporary file system — a RAM-backed filesystem; contents are lost on reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol issues |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot |
| **nofail** | A mount option meaning "don't panic if this device is missing" |
| **noatime** | A mount option that skips updating file access timestamps, reducing writes |
| **Samba (smbd)** | The SMB/CIFS protocol server, allowing file sharing with Windows, macOS, and Linux clients |
| **systemd** | The init system and service manager used by most modern Linux distributions |
| **Docker** | A platform for running applications in isolated containers |
| **Nginx** | A high-performance web server and reverse proxy |
| **drift** | The difference between declared intent (defined) and observed reality (detected) in infrastructure |
| **overlayroot-chroot** | A command that enters the persistent base image's root filesystem, allowing writes that survive reboot |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:32 PM EST.*
