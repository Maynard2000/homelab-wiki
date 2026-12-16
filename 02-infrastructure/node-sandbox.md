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
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to `cmdline.txt` |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service Configurations

**EE Kanban Web Server** — A systemd unit (`ee-kanban-web.service`) runs a Python 3 static HTTP server on port **8088**, serving files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Samba Share** — An authenticated share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and standard `0664`/`0775` masks.

**Nginx Container** — A Docker container (`nginx_sandbox`) runs `nginx:alpine` with host port **8088** mapped to container port 80, using `restart_policy: unless-stopped`.

### Overlayroot-Chroot Pattern

Because the root is read-only, enabling services requires writing into the base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

The same technique persists the SSD fstab entry in `setup_sandbox_ssd.yml`, ensuring the mount survives reboots even though `/etc/fstab` itself lives on the immutable base.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `multi-user.target` |
| `docker.service` | system | enabled via overlayroot-chroot |
| `smbd.service` | system | enabled via overlayroot-chroot |

### Playbook Execution Order

1. **`fix_sandbox_usb_quirk.yml`** — Patches `cmdline.txt`, reboots to apply USB quirk.
2. **`sandbox-immutable.yml`** — Installs overlayroot, writes config, rebuilds initramfs.
3. **`setup_sandbox_ssd.yml`** — Formats SSD, mounts at `/mnt/ssd`, persists fstab via overlayroot-chroot.
4. **`enable_sandbox_services.yml`** — Enables Docker and Samba in the base image, starts them, launches `ee-kanban` via `docker compose up -d` from `/mnt/ssd/ee-kanban`.
5. **`sandbox_nginx.yml`** — Ensures Docker is present, deploys Nginx container, verifies HTTP 200 on port 8088.
6. **`deploy_ee_kanban_sandbox.yml`** — Configures Samba share and Kanban web systemd unit.

### Drift Status

The node reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative service entries.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **SMB** | Server Message Block — the network file-sharing protocol used by Samba. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the Linux file that declares which filesystems mount at boot and where. |
| **initramfs** | Initial RAM Filesystem — a temporary root loaded by the kernel early in boot to load drivers and set up the real root filesystem. |
| **tmpfs** | A temporary filesystem that lives in RAM; contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, discarding changes on reboot. |
| **overlayroot-chroot** | A command that lets you enter and modify the *base* (read-only) image from within the overlay environment — necessary for persistent config changes. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines over SSH. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node. Zero drift means reality matches intent. |
| **Samba / smbd** | A free reimplementation of SMB file-sharing for Linux; `smbd` is the daemon that serves files and printers. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight Docker containers. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a single YAML file. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:36 AM EST.*
