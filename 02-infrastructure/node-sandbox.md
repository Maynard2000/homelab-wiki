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
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088→80 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | 445 | systemd, share `ee-workspace` |
| Docker | — | systemd, `docker.io` package |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` only (`guest ok = no`, `force user = maynard`). The Kanban web server runs as a static file server from `/srv/ee-workspace/web` via a systemd unit (`ee-kanban-web.service`) with `Restart=always`.

### Overlayroot-Chroot Pattern

Because the root is read-only, enabling services and persisting fstab entries requires the `overlayroot-chroot` wrapper. This executes commands inside the writable overlay context:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This pattern is used in both `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` to write fstab entries and enable units that survive across overlay rebuilds.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `LABEL=ee-ssd` (fstab entry persisted in base image).
4. **Services** start: Docker, smbd, ee-kanban-web.

### Key Deployment Steps

| Step | Playbook | Notes |
|---|---|---|
| 1. USB quirk | `fix_sandbox_usb_quirk.yml` | Reboots with 120s timeout |
| 2. SSD format | `setup_sandbox_ssd.yml` | ext4, `-E nodiscard` |
| 3. Overlayroot | `sandbox-immutable.yml` | Rebuilds initramfs |
| 4. Services | `enable_sandbox_services.yml` | Uses overlayroot-chroot |
| 5. Nginx | `sandbox_nginx.yml` | Verifies HTTP 200 on 8088 |
| 6. Kanban | `deploy_ee_kanban_sandbox.yml` | Samba + web unit |

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state. No services are formally registered in the profile's service list (`defined: []`), meaning service management is handled entirely through playbooks rather than profile-level declarations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel early in boot to prepare the real root. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **USB quirk** | A kernel flag that forces specific USB device behavior (here `:u` means "use usb-storage driver, ignore quirks table"). |
| **fstab** | `/etc/fstab` — system file listing filesystems to mount at boot. |
| **systemd unit** | A service definition file (`.service`) managed by systemd, the init system on modern Linux. |
| **Samba (smbd)** | A service providing file sharing over the SMB/CIFS protocol, commonly used for Windows-compatible network shares. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **Drift** | The difference between declared (defined) configuration and observed (detected) reality on a node. |
| **nodiscard** | An ext4 mount/format option disabling TRIM/discard commands — useful over USB where TRIM is unreliable. |
| **overlayroot-chroot** | A command that executes inside the writable overlay context, allowing persistent config changes on an otherwise immutable system. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:00 AM EST.*
