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
| Nginx (`nginx:alpine`) | 8088→80 | Docker container |
| EE Kanban web | 8088 | systemd (Python HTTP) |
| Samba (`smbd`) | — | System service |
| Docker | — | System service |

The Nginx container (`nginx_sandbox`) runs `nginx:alpine` with restart policy `unless-stopped`, mapping host port 8088 to container port 80. The EE Kanban static web server runs as a systemd unit (`ee-kanban-web.service`) using `python3 -m http.server 8088` from `/srv/ee-workspace/web`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Working Inside the Immutable Root

Because the root is read-only, persistent service enablement and fstab edits must be written into the base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This chroots into the underlying read-only layer so changes survive across reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook → tmpfs overlay mounted on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (`LABEL=ee-ssd`).
4. **Services** start: Docker, Samba, `ee-kanban-web`.

### Key systemd Units

| Unit | Trigger | Action |
|---|---|---|
| `ee-kanban-web.service` | `network.target` | Python HTTP on :8088 |
| `docker.service` | Enabled via chroot | Container runtime |
| `smbd.service` | Enabled via chroot | File sharing |

### Playbook Execution Order

For a fresh sandbox build, run in sequence:

1. `sandbox-immutable.yml` — install overlayroot, rebuild initramfs
2. `fix_sandbox_usb_quirk.yml` — patch `cmdline.txt`, reboot
3. `setup_sandbox_ssd.yml` — format SSD, mount, persist fstab via chroot
4. `enable_sandbox_services.yml` — enable Docker & Samba in base image
5. `sandbox_nginx.yml` — deploy Nginx container, verify HTTP 200
6. `deploy_ee_kanban_sandbox.yml` — configure Samba share + Kanban web

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift**: defined state, detected state, and future state are all `active`. No loaded models are assigned to this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable tmpfs over a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root before systemd starts. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally clean them; often disabled over USB. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol bugs. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS (the Windows file-sharing protocol). |
| **fstab** | `/etc/fstab` — a file listing filesystems to mount at boot. |
| **drift** | The difference between declared (defined) configuration and what's actually running (detected); zero drift means perfect alignment. |
| **IaC** | Infrastructure as Code — managing servers through declarative code (here, Ansible playbooks) rather than manual configuration. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:24 AM EST.*
