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
| EE Kanban web | 8088 | systemd (Python HTTP) |
| Samba (`smbd`) | — | systemd |
| Docker | — | systemd |

The Nginx container maps host port `8088` to container port `80` with an `unless-stopped` restart policy. The EE Kanban static web server runs as a dedicated systemd unit (`ee-kanban-web.service`) serving from `/srv/ee-workspace/web` via `python3 -m http.server` on port `8088`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent changes (fstab entries, enabled services) must be written into the **base image** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This command writes into the read-only base layer so the change survives reboots. The `enable_sandbox_services.yml` playbook uses this pattern for both Docker and Samba.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `LABEL=ee-ssd` from fstab.
4. **Services** start: Docker, Samba, and `ee-kanban-web`.

### Key systemd Units

| Unit | Trigger | Action |
|---|---|---|
| `ee-kanban-web.service` | `network.target` | Python HTTP on 8088 |
| `docker.service` | boot | Container runtime |
| `smbd.service` | boot | File sharing |

The `ee-kanban-web.service` runs as user `maynard`, with `Restart=always` and `WantedBy=multi-user.target`.

### Deployment Workflow

1. Run `fix_sandbox_usb_quirk.yml` — patches `cmdline.txt`, reboots.
2. Run `sandbox-immutable.yml` — installs overlayroot, rebuilds initramfs.
3. Run `setup_sandbox_ssd.yml` — formats SSD, persists fstab via `overlayroot-chroot`.
4. Run `enable_sandbox_services.yml` — enables Docker/Samba in base image.
5. Run `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploys workloads.

### Drift Status

The node reports **zero drift**: defined state matches detected state. No services are formally registered in the node YAML (`services.defined: []`), meaning workloads are managed ad-hoc via playbooks rather than declared in the infrastructure profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (Windows file-sharing standard). |
| **drift** | The difference between declared (desired) state and detected (actual) state of a node. |
| **IaC** | Infrastructure as Code — managing servers through declarative code (e.g., Ansible) rather than manual steps. |
| **UD** | Unattended/Upgraded — in model filenames, indicates a pre-quantized or upgraded model variant. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:51 AM EST.*
