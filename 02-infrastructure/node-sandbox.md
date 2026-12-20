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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd + Python HTTP |
| Samba (`smbd`) | — | File share |
| Docker | — | Container runtime |

The Nginx container maps host port `8088` to container port `80` and uses an `unless-stopped` restart policy. The EE Kanban web service runs a static Python HTTP server on port `8088` from `/srv/ee-workspace/web`.

### Samba Share

A Samba share named `ee-workspace` is configured for authenticated access only:

- **Path:** `/srv/ee-workspace`
- **Valid user:** `maynard`
- **Permissions:** `0664` files, `0775` directories
- **Guest access:** disabled

### Docker & Samba Persistence

Because the root filesystem is read-only, enabling services requires writing inside the overlay's persistent layer using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This ensures service enablement survives reboots even though the base root is immutable.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook (installed by `update-initramfs -u`).
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **Root** mounts as tmpfs overlay (`1536m` writable layer).
4. **fstab** entry mounts `LABEL=ee-ssd` at `/mnt/ssd`.
5. **systemd** starts enabled services (Docker, smbd, ee-kanban-web).

### Key systemd Units

| Unit | Trigger | Action |
|---|---|---|
| `ee-kanban-web.service` | `network.target` | Python HTTP on 8088 |
| `docker.service` | boot | Container runtime |
| `smbd.service` | boot | Samba file sharing |

The `ee-kanban-web.service` runs as user `maynard`, uses `Restart=always`, and is enabled via `WantedBy=multi-user.target`.

### Playbook Execution Order

For initial provisioning, run in sequence:

1. `fix_sandbox_usb_quirk.yml` — patches kernel cmdline, reboots
2. `sandbox-immutable.yml` — installs overlayroot, rebuilds initramfs
3. `setup_sandbox_ssd.yml` — formats SSD, persists fstab via `overlayroot-chroot`
4. `enable_sandbox_services.yml` — enables Docker & Samba in persistent layer
5. `sandbox_nginx.yml` — deploys Nginx container, verifies HTTP 200
6. `deploy_ee_kanban_sandbox.yml` — configures Samba share + Kanban web

### Drift Status

The node reports **zero drift** — all defined roles match detected reality. No services are formally defined in the node YAML (`services.defined: []`), meaning service state is managed entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel to prepare the real root |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **SSD** | Solid State Drive — flash-based storage with no moving parts |
| **USB quirk** | A kernel parameter that forces specific driver behavior for a USB device |
| **fstab** | `/etc/fstab` — file listing filesystems to mount at boot |
| **systemd** | The init system and service manager on modern Linux |
| **Samba (smbd)** | Software providing file/printer sharing via SMB protocol (Windows-compatible) |
| **Nginx** | A high-performance web server and reverse proxy |
| **Docker** | A platform for running applications in isolated containers |
| **drift** | The difference between declared intent (defined) and observed reality (detected) |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling garbage collection |
| **nodiscard** | An ext4 mount option disabling TRIM/discard passthrough (useful over USB) |
| **overlayroot-chroot** | A command to execute operations inside the persistent overlay layer of an immutable root |

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:14 PM EST.*
