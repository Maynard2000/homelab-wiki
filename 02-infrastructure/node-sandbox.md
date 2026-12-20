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
| `setup_sandbox_ssd.yml` | Format, mount & persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba persistently |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

### Enabling Services on an Immutable Root

Because the root filesystem is read-only, standard `systemctl enable` calls won't persist. The `enable_sandbox_services.yml` playbook works around this by entering the base image via `overlayroot-chroot`:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the systemd symlinks into the underlying read-only image so they survive reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted inside the base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Docker** and **smbd** start as enabled services.

### Key systemd Units

**`ee-kanban-web.service`** — a static file server for Kanban HTML:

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

### Nginx Container Deployment

The `sandbox_nginx.yml` playbook pulls `nginx:alpine`, maps host port `8088` to container port `80`, sets `restart_policy: unless-stopped`, and verifies HTTP 200 with a retry loop (10 attempts, 2s delay).

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected reality, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML's service list; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that overrides default USB device behavior (here, forcing the `u` "unusual" storage protocol). |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS (the Windows file-sharing protocol). |
| **fstab** | `/etc/fstab` — a file listing filesystems to mount at boot. |
| **Docker** | A platform for running applications in isolated containers. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure machines over SSH. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment. |
| **`overlayroot-chroot`** | A command that enters the underlying read-only base image so persistent changes (fstab edits, systemctl enable) can be made. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:29 PM EST.*
