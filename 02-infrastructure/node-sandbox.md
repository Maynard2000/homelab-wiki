# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI sandbox environment. Its defining architectural characteristic is an **immutable root filesystem** — all changes to the base OS are ephemeral and reset on reboot. This makes it ideal for testing Ansible playbooks, validating container deployments, and experimenting with services without risking permanent configuration drift.

The node runs **overlayroot** in tmpfs mode (`tmpfs:size=1536m`), meaning the root filesystem is a RAM-backed overlay on top of a read-only base image. Persistent data lives on an externally attached USB SSD mounted at `/mnt/ssd`. This separation of ephemeral OS state from persistent storage is the core design principle.

### Roles

| Role | Description |
|------|-------------|
| `staging-worker` | Pre-production testing target |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable OS environment |

The node is registered, active, and shows **zero drift** between defined and detected state. No LLM models are loaded — this is not an inference node.

---

## Configuration & Components

### Immutable Root Filesystem

The `sandbox-immutable.yml` playbook installs the `overlayroot` package and writes `/etc/overlayroot.conf`:

```ini
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After configuration, `update-initramfs -u` rebuilds the initramfs so the overlayroot hook activates at boot. To update the base OS, you must temporarily disable the overlay (`-e overlay_mode=disabled`), reboot, apply patches, then re-enable.

### USB SSD Storage

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles formatting, immediate mounting, and persistence of the fstab entry inside the read-only rootfs via `overlayroot-chroot`. Mount options are `defaults,noatime,nofail` to avoid boot hangs if the drive is absent.

A companion playbook, `fix_sandbox_usb_quirk.yml`, appends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and reboots the node. This forces the USB mass-storage driver to bind in UAS (USB Attached SCSI) mode, resolving enumeration or performance issues with the ASMedia bridge.

### Service Persistence on an Immutable Root

Because the root filesystem resets on reboot, enabling services requires writing into the overlay's persistent layer. The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the overlay, ensuring those units survive reboots. It then starts both services immediately and launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Deployed Services

| Service | Port | Mechanism |
|---------|------|-----------|
| Samba (`smbd`) | 445 | Authenticated share for `maynard` |
| EE Kanban Web | 8088 | Python `http.server` systemd unit |
| Docker | 2375 | Container runtime |
| Nginx (container) | 8088→80 | `nginx:alpine` via Docker |

The Samba share (`deploy_ee_kanban_sandbox.yml`) exposes `/srv/ee-workspace` as `[ee-workspace]`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`. The Kanban web server runs as a systemd unit (`ee-kanban-web.service`) executing `python3 -m http.server 8088` from the workspace's `web/` directory.

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container mapped `8088:80` with a `restart_policy: unless-stopped`, then verifies HTTP 200 from localhost with retries.

---

## Deployment & Wiring

### Playbook Execution Order

| Order | Playbook | Purpose |
|-------|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | Kernel USB quirk + reboot |
| 2 | `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| 3 | `sandbox-immutable.yml` | Enable overlayroot |
| 4 | `enable_sandbox_services.yml` | Persist & start services |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba + Kanban web |
| 6 | `sandbox_nginx.yml` | Nginx container |

### Systemd Units

The `ee-kanban-web.service` unit is deployed via `ansible.builtin.copy` with mode `0644`:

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

Handlers reload systemd and restart `smbd` on config changes.

### Key Ports

| Port | Protocol | Service |
|------|----------|---------|
| 445 | SMB | Samba file share |
| 8088 | HTTP | Kanban / Nginx |

### Drift & State

The node's `profile_infra.yaml` entry confirms `drift: none` — defined roles match detected roles exactly. No services are formally registered in the profile's service list (they are managed ad-hoc via playbooks rather than declared in the infrastructure profile), reflecting the sandbox's role as a disposable testing ground rather than a production service host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Linux mechanism that layers a writable tmpfs overlay on top of a read-only root filesystem; changes vanish on reboot. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile — data is lost on power-off. |
| **initramfs** | Initial RAM filesystem; a minimal root loaded by the kernel at boot to mount the real root filesystem. |
| **UAS** | USB Attached SCSI; a protocol enabling faster, more efficient USB mass-storage communication. |
| **ext4** | Fourth Extended filesystem; a standard Linux journaling filesystem. |
| **fstab** | Filesystem table (`/etc/fstab`); declares which storage devices mount where at boot. |
| **Samba / smbd** | SMB/CIFS file-sharing service for Linux; allows Windows, macOS, and Linux clients to access shared directories. |
| **CI/CD** | Continuous Integration / Continuous Deployment; automated pipelines that test and ship code changes. |
| **drift** | Divergence between declared intent (defined state) and actual machine state (detected state). |
| **systemd unit** | A service definition file managed by systemd, the init system on modern Linux. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML manifest. |
| **overlayroot-chroot** | A command that enters the overlay's writable layer as a chroot, allowing persistent config changes on an otherwise immutable system. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:17 PM EST.*
