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
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Overlayroot-Chroot Pattern

Because the root is read-only, enabling services requires writing into the **base image** via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures the service enablement persists across reboots even though the live overlay is ephemeral.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook, mounting tmpfs overlay on the SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted in the base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Steps

| Step | Command / Action |
|---|---|
| Format SSD | `mkfs.ext4 -L ee-ssd -E nodiscard /dev/sda1` |
| Persist fstab | `overlayroot-chroot` writes fstab entry |
| Apply USB quirk | Prepend to `/boot/firmware/cmdline.txt`, reboot |
| Enable services | `overlayroot-chroot systemctl enable …` |
| Deploy Nginx | `docker run` with port mapping `8088:80` |

### Nginx Container

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container named `nginx_sandbox` with restart policy `unless-stopped`, mapping host port **8088** to container port **80**. A post-deploy health check polls `http://{{ ansible_host }}:8088` with up to 10 retries (2 s delay) before reporting success.

### EE Kanban Web Service

The `deploy_ee_kanban_sandbox.yml` playbook creates a systemd unit `ee-kanban-web.service` that runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`, with `Restart=always` and `WantedBy=multi-user.target`. It also configures the Samba share and restarts `smbd` via handler.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected state, no services are defined or detected at the profile level (services are managed at the playbook level), and the node is fully active.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (data lost on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **SSD** | Solid-State Drive — persistent flash-based storage with no moving parts. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (the protocol Windows uses for file sharing). |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |
| **overlayroot-chroot** | A command that lets you modify the *base* (read-only) image from within a running overlay session, so changes persist across reboots. |
| **Drift** | The difference between declared intent (what you want) and detected reality (what the machine actually has). Zero drift means perfect alignment. |
| **Ansible playbook** | A YAML file describing a set of automation tasks to run on target hosts. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which data blocks are no longer in use; `nodiscard` disables it (useful over USB where TRIM may be unreliable). |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:48 PM EST.*
