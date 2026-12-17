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
| `deploy_ee_kanban_sandbox.yml` | Samba share + web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| EE Kanban Web | 8088 | systemd (python3 http.server) |
| Nginx (Docker) | 8088→80 | container (`nginx:alpine`) |
| Samba (`smbd`) | — | native, auth-required |
| Docker | — | native, enabled |

The **EE Kanban** static web server runs as a systemd unit (`ee-kanban-web.service`) under user `maynard`, serving from `/srv/ee-workspace/web` on port **8088**. A separate Nginx container (`nginx_sandbox`) also maps host port 8088 to container port 80 — these should not run simultaneously on the same port.

The Samba share `[ee-workspace]` exposes `/srv/ee-workspace` with authenticated access restricted to user `maynard`, using `force user = maynard` and group-writable masks (`0664`/`0775`).

### Overlayroot-Chroot Pattern

Because the root is read-only, services that need persistent enablement (Docker, Samba) are enabled inside the base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the systemd symlinks into the read-only base layer so they survive reboots. The `setup_sandbox_ssd.yml` playbook uses the same pattern to persist the `/etc/fstab` entry for the SSD mount.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `LABEL=ee-ssd` (fstab entry persisted in base).
4. **Services** start: Docker, Samba, and `ee-kanban-web` (all enabled in base image).

### Key Deployment Commands

| Action | Command |
|---|---|
| Full immutable setup | `ansible-playbook sandbox-immutable.yml` |
| Patch base OS | `ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled` |
| Re-apply SSD mount | `ansible-playbook setup_sandbox_ssd.yml` |
| Fix USB enumeration | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Enable services | `ansible-playbook enable_sandbox_services.yml` |
| Deploy Kanban stack | `ansible-playbook deploy_ee_kanban_sandbox.yml` |

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active`. No services are formally registered in the node YAML's service list, meaning service state is managed entirely through playbooks rather than declarative service definitions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, discarding all changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root before systemd takes over. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them; often disabled over USB. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (the Windows file-sharing standard). `smbd` is the daemon. |
| **systemd unit** | A configuration file that tells systemd how to start, stop, and manage a service or process. |
| **fstab** | `/etc/fstab` — the file listing all filesystems to mount at boot. |
| **drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment. |
| **Ansible playbook** | A YAML file describing a sequence of automation tasks to configure or deploy something. |
| **overlayroot-chroot** | A command that enters the read-only base image's environment so you can make persistent changes to it. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:38 AM EST.*
