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

The sandbox exposes services via Docker containers and native systemd units. Port **8088** is shared between two deployments depending on which is active:

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088→80 | Docker container |
| EE Kanban web | 8088 | systemd + Python HTTP |
| Docker Engine | — | systemd, enabled |
| Samba (`smbd`) | 139/445 | systemd, enabled |

### Samba Share: `ee-workspace`

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. The share is browseable and writable, with file masks set to `0664` and directory masks to `0775`.

### Docker & Container Management

Docker is enabled inside the read-only rootfs using `overlayroot-chroot`, which writes into the persistent overlay layer. The `enable_sandbox_services.yml` playbook runs `systemctl enable docker.service smbd.service` inside the chroot, then starts both services. The `sandbox_nginx.yml` playbook adds user `maynard` to the `docker` group and deploys an `nginx:alpine` container with restart policy `unless-stopped`.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service`, `smbd.service`, and `ee-kanban-web.service`.

### Key systemd Units

**`ee-kanban-web.service`** — a static web server for Kanban HTML files:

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

When provisioning a fresh sandbox, run playbooks in this sequence:

1. `fix_sandbox_usb_quirk.yml` — patches `cmdline.txt` and reboots
2. `sandbox-immutable.yml` — installs overlayroot, rebuilds initramfs
3. `setup_sandbox_ssd.yml` — formats SSD, persists fstab via chroot
4. `enable_sandbox_services.yml` — enables Docker & Samba in overlay
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploys workload

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift**: all three defined roles are detected, status is `active`, and no services are defined at the profile level (services are managed entirely through playbooks). No models are loaded on this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — persistent flash-based storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol bugs. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba / smbd** | A service that provides file sharing over SMB/CIFS protocol, compatible with Windows, macOS, and Linux. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **chroot** | Change root — temporarily changing the apparent root directory for a process, used here to write into the persistent overlay layer. |
| **Ansible playbook** | A YAML file defining automated tasks and configurations to apply to target hosts. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:01 PM EST.*
