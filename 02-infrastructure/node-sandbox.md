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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk, reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web.service`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlay |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` only, with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Enabling Services Inside the Overlay

Because the root filesystem is read-only at runtime, enabling systemd services requires writing through `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the symlinks into the persistent overlay layer so they survive reboots. The `enable_sandbox_services.yml` playbook then starts both services immediately.

### Docker & Container Workloads

The `sandbox_nginx.yml` playbook installs `docker.io`, adds user `maynard` to the `docker` group, and runs an `nginx:alpine` container with port mapping `8088:80`. A verification task polls `http://<host>:8088` until HTTP 200 is returned (10 retries, 2s delay). The `enable_sandbox_services.yml` playbook also brings up a `docker compose` stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook — root becomes tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (`LABEL=ee-ssd`).
4. **Services** start: Docker, Samba, `ee-kanban-web`.

### Key systemd Units

| Unit | Trigger | Action |
|---|---|---|
| `ee-kanban-web.service` | `network.target` | Python3 HTTP server on 8088 |
| `smbd.service` | multi-user | Samba daemon |
| `docker.service` | multi-user | Container runtime |

The `ee-kanban-web.service` runs as user `maynard`, working directory `/srv/ee-workspace/web`, with `Restart=always` for resilience.

### Provisioning Order

When building a fresh sandbox from scratch, apply playbooks in this sequence:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `sandbox-immutable.yml` — overlayroot + initramfs rebuild
3. `setup_sandbox_ssd.yml` — format, mount, persist fstab
4. `enable_sandbox_services.yml` — Docker & Samba
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — workloads

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift**: all three roles are both defined and detected. No services are formally registered in the node YAML (`services.defined: []`), meaning container and systemd services are managed entirely through playbooks rather than the central service registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory by the kernel early in boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them; often disabled over USB. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (the Windows file-sharing standard). |
| **Docker** | A platform for running applications in isolated containers. |
| **Ansible** | An automation tool that configures machines by running declarative YAML "playbooks" over SSH. |
| **Drift** | The difference between what is *defined* (intended state) and what is *detected* (actual state) on a node. Zero drift means perfect alignment. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device that doesn't enumerate or behave correctly with default drivers. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:41 AM EST.*
