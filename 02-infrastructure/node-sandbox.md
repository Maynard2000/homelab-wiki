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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD persistently |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlay |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; the active service depends on which playbook was run last.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts Docker and launches an `ee-kanban` compose stack from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys a standalone `nginx:alpine` container with restart policy `unless-stopped`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook → tmpfs overlay mounted on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted inside the base image via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, and any custom units.

### Persisting Changes on an Immutable Root

Because the root resets on reboot, critical configuration must be written into the **base image** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This technique is used in both `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` (for the fstab entry).

### Key Playbook Workflows

**Initial provisioning order:**

1. `fix_sandbox_usb_quirk.yml` — patch `cmdline.txt`, reboot.
2. `sandbox-immutable.yml` — install overlayroot, rebuild initramfs, reboot.
3. `setup_sandbox_ssd.yml` — format SSD, mount, persist fstab in base image.
4. `enable_sandbox_services.yml` — enable Docker/Samba in base image, start them.
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploy workload.

**Updating the base OS:**

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, apply patches
ansible-playbook sandbox-immutable.yml  # re-enables overlay
```

### systemd Units

The `ee-kanban-web.service` runs a Python HTTP server (`python3 -m http.server 8088`) from `/srv/ee-workspace/web` under user `maynard` with `Restart=always`. It is enabled and started via the deploy playbook's handler.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that works around hardware-specific bugs in USB device enumeration or communication. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Samba (smbd)** | A service that provides file-sharing over the SMB/CIFS protocol, allowing Linux to share files with Windows/macOS clients. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |
| **Ansible playbook** | A YAML file containing ordered tasks that Ansible executes on target hosts to configure or deploy software. |
| **overlayroot-chroot** | A command that enters the *base* (persistent) filesystem rather than the active overlay, allowing permanent changes. |
| **Drift** | The difference between defined (desired) state and detected (actual) state in infrastructure management. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:54 PM EST.*
