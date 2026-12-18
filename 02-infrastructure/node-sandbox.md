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
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to `cmdline.txt`, reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba inside overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web.service`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

> **Note:** Both Nginx and EE Kanban web bind to port **8088** — they cannot run simultaneously. The Nginx container serves as a lightweight reverse proxy or static site, while `ee-kanban-web` runs a Python `http.server` from `/srv/ee-workspace/web`.

### Samba Share: `ee-workspace`

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (guest access disabled)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`
- **Force user:** `maynard`

### Docker & Service Persistence

Because the root filesystem is read-only, enabling services requires writing inside the persistent base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures services survive reboots by writing unit enablement symlinks into the read-only base layer.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via the `fstab` entry persisted in the base image.
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Steps

| Step | Command / Method |
|---|---|
| Apply USB quirk | `fix_sandbox_usb_quirk.yml` → edit `cmdline.txt`, reboot |
| Format SSD | `setup_sandbox_ssd.yml` → `ext4`, label `ee-ssd`, `nodiscard` |
| Persist fstab | `overlayroot-chroot` writes to base `/etc/fstab` |
| Enable services | `overlayroot-chroot` runs `systemctl enable` |
| Deploy Nginx | `sandbox_nginx.yml` → Docker, port `8088:80` |
| Deploy Kanban | `deploy_ee_kanban_sandbox.yml` → systemd + Samba |

### Drift Status

The node YAML confirms **zero drift** — all defined roles match detected reality, and the node status is `active` across defined, detected, and future states. No services are currently defined in the node YAML's service list, meaning service configuration is managed entirely through playbooks rather than declarative node state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed before the real root filesystem is mounted. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which blocks are no longer in use so it can internally erase them. `nodiscard` disables this, often used over USB where TRIM isn't reliably supported. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or protocol issues. |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points the OS should mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux machines share files over the SMB/CIFS protocol, compatible with Windows, macOS, and Linux clients. |
| **Docker** | A platform for running applications in isolated containers — lightweight, portable, and self-contained. |
| **Ansible** | An automation tool that configures and deploys systems using YAML-based playbooks and declarative task definitions. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means they match perfectly. |
| **`overlayroot-chroot`** | A command that lets you run commands inside the persistent base image (beneath the overlay), used to make changes that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:44 AM EST.*
