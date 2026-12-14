# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI/CD environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

### Immutable Root via Overlayroot

The root filesystem runs in **tmpfs overlay mode** (`tmpfs:size=1536m`). A read-only base image sits on the SD card, and a writable RAM-backed overlay is layered on top at boot. Any writes — package installs, config edits, file creation — vanish on reboot. To update the base OS, you disable the overlay, reboot, patch, then re-enable it.

### Persistent Storage: USB SSD

Because the root is ephemeral, persistent data lives on an externally attached USB SSD:

| Component | Detail |
|---|---|
| Device | ASMedia `174c:55aa` |
| Filesystem | ext4, label `ee-ssd` |
| Mount point | `/mnt/ssd` |
| Mount options | `defaults,noatime,nofail` |

A USB storage quirk (`usb-storage.quirks=174c:55aa:u`) is applied via `/boot/firmware/cmdline.txt` to ensure reliable device enumeration.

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
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Immutable Root Configuration

The `sandbox-immutable.yml` playbook installs the `overlayroot` package and writes `/etc/overlayroot.conf`:

```yaml
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After writing the config, it rebuilds the initramfs (`update-initramfs -u`) so the overlayroot hook activates at boot.

### SSD Setup

The `setup_sandbox_ssd.yml` playbook formats `/dev/sda1` as ext4 with `-E nodiscard` (appropriate for USB), creates `/mnt/ssd`, and persists the fstab entry **inside the overlayroot chroot** so the mount survives re-enabling the immutable root:

```bash
overlayroot-chroot /bin/bash -c '
  mkdir -p /mnt/ssd
  echo "LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2" >> /etc/fstab
'
```

### Services on Sandbox

| Service | Port | Type |
|---|---|---|
| Docker | — | System service |
| Samba (`smbd`) | 445 | System service |
| Nginx container | 8088→80 | Docker (`nginx:alpine`) |
| `ee-kanban-web` | 8088 | systemd (Python HTTP) |

The `enable_sandbox_services.yml` playbook enables Docker and Samba **permanently** by running `systemctl enable` inside the overlayroot chroot, then starts them in the active session.

### EE Kanban Workspace

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and creates a systemd unit `ee-kanban-web.service` that serves static Kanban HTML on port **8088** via Python's built-in HTTP server.

---

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| 8088 | Nginx / ee-kanban-web | HTTP |
| 445 | Samba (smbd) | SMB |

### Systemd Units

- **`ee-kanban-web.service`** — runs as user `maynard`, working directory `/srv/ee-workspace/web`, restarts always, enabled at `multi-user.target`.
- **`docker.service`** and **`smbd.service`** — enabled via overlayroot-chroot for persistence across reboots.

### Deployment Order

1. **USB quirk** (`fix_sandbox_usb_quirk.yml`) — patches cmdline, reboots.
2. **SSD setup** (`setup_sandbox_ssd.yml`) — formats, mounts, persists fstab.
3. **Immutable root** (`sandbox-immutable.yml`) — installs overlayroot, rebuilds initramfs, reboots.
4. **Services** (`enable_sandbox_services.yml`) — enables Docker/Samba in chroot, starts them.
5. **Workloads** (`sandbox_nginx.yml`, `deploy_ee_kanban_sandbox.yml`) — deploys containers and web services.

### Drift Status

The node's status is **active** with **no drift** — defined roles match detected roles exactly. No models are loaded on this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | A temporary filesystem that lives in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Linux mechanism that layers a writable overlay on top of a read-only root filesystem. Changes are discarded on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard, journaling Linux filesystem. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **SMB / Samba** | Server Message Block protocol / Samba — the Linux implementation for file and print sharing over a network. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Drift** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means the node matches its configuration exactly. |
| **Chroot** | Changing the apparent root directory for a process — here used to modify the base image while the overlay is active. |
| **USB quirk** | A kernel parameter that works around hardware-specific bugs in USB device enumeration or behavior. |

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:56 PM EST.*
