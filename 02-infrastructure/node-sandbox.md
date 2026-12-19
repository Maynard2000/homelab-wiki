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

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, mounts it at `/mnt/ssd`, then uses `overlayroot-chroot` to persist the fstab entry inside the read-only base image.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the base image, then starts both services. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**`sandbox_nginx.yml`** installs Docker, adds user `maynard` to the `docker` group, and runs an `nginx:alpine` container mapping host port **8088** → container port **80**. A post-deploy health check polls `http://<host>:8088` until HTTP 200.

**`deploy_ee_kanban_sandbox.yml`** configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only) and creates a systemd unit `ee-kanban-web.service` that serves static HTML via `python3 -m http.server` on port **8088**.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (Docker) | 8088 | Container |
| ee-kanban-web | 8088 | systemd |
| Samba (smbd) | 445 | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and ee-kanban-web target port 8088. Only one should be active at a time, or port mapping must be adjusted.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook — root becomes read-only with a 1536 MB tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** mounts `/mnt/ssd` via the fstab entry persisted by `overlayroot-chroot`.
4. **systemd** starts `docker.service`, `smbd.service`, and `ee-kanban-web.service` (all enabled in the base image).

### Applying Changes

Because the root is ephemeral, persistent changes require writing into the base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable <service>'
```

To patch the base OS itself:

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, make changes
ansible-playbook sandbox-immutable.yml  # re-enable overlay
```

### Drift Status

The node YAML reports **drift: none** — all defined roles match detected roles, and no future roles are planned. The node is fully converged.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that makes the root filesystem read-only by layering a writable overlay on top. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem, a standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard commands (useful over USB). |
| **USB quirk** | A kernel flag that works around hardware-specific USB enumeration or protocol issues. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **Samba (smbd)** | A service that provides file sharing over SMB/CIFS protocol, compatible with Windows. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **fstab** | `/etc/fstab` — a file listing disk partitions and mount points to be mounted at boot. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:43 AM EST.*
