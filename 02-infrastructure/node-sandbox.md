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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

The node runs containerized and native services on persistent storage:

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088→80 | Docker |
| EE Kanban web | 8088 | systemd |
| Samba (`smbd`) | 445 | native |
| Docker | — | native |

The Nginx container (`nginx_sandbox`) runs with `restart_policy: unless-stopped` and maps host port 8088 to container port 80. The EE Kanban static web server uses `python3 -m http.server 8088` under systemd, serving from `/srv/ee-workspace/web`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured for user `maynard`:

- **Path:** `/srv/ee-workspace`
- **Access:** writable, no guest, `force user = maynard`
- **Masks:** `create 0664`, `directory 0775`

### Docker on Immutable Root

Because the root filesystem resets on reboot, Docker and Samba are enabled inside the persistent overlay using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the systemd enable symlinks into the base image layer so services survive reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and any SSD-hosted containers.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format ext4, mount, persist fstab |
| 4 | `enable_sandbox_services.yml` | Enable Docker/Samba in base image |
| 5 | `sandbox_nginx.yml` | Pull & run Nginx container |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba + Kanban web |

### Systemd Units

The `ee-kanban-web.service` unit runs as user `maynard`, working directory `/srv/ee-workspace/web`, with `Restart=always` and `WantedBy=multi-user.target`. The playbook uses a handler to reload systemd and restart the service after deployment.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node YAML's `services` block; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded into memory during early boot to mount the real root. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol bugs. |
| **fstab** | `/etc/fstab` — the file listing filesystems to mount at boot. |
| **systemd** | The init system and service manager on modern Linux; manages unit files for services, mounts, and timers. |
| **Samba / smbd** | A service that implements SMB/CIFS protocol, allowing Linux to share files with Windows and other clients. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **drift** | The difference between declared intent (defined) and observed reality (detected) in infrastructure. |
| **Ansible playbook** | A YAML file describing a sequence of automation tasks to configure or deploy something. |
| **overlayroot-chroot** | A command that enters the persistent base-image layer so changes survive reboots on an immutable system. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:37 AM EST.*
