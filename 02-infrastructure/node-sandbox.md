# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its registration handshake with the inventory system.

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Installs overlayroot, configures tmpfs overlay, rebuilds initramfs |
| `setup_sandbox_ssd.yml` | Formats USB SSD as ext4, mounts at `/mnt/ssd`, persists fstab |
| `fix_sandbox_usb_quirk.yml` | Injects USB quirk into `cmdline.txt`, reboots to apply |
| `enable_sandbox_services.yml` | Enables Docker & Samba inside the read-only rootfs via `overlayroot-chroot` |
| `deploy_ee_kanban_sandbox.yml` | Configures Samba share and static web server for Kanban workspace |
| `sandbox_nginx.yml` | Deploys Nginx in a Docker container on port 8088 |

### Key Services

**Samba (smbd):** An authenticated share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user` and specific create/directory masks (`0664`/`0775`). Guest access is disabled.

**EE Kanban Web:** A systemd unit (`ee-kanban-web.service`) runs a Python 3 HTTP server on **port 8088**, serving static files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Nginx (Docker):** A container named `nginx_sandbox` runs `nginx:alpine` with host port **8088** mapped to container port 80. The playbook includes a health-check loop that polls until HTTP 200 is returned.

> **Note:** Both the Kanban web server and Nginx container target port 8088. Only one can bind at a time — they are likely used in different configurations or at different times.

### Read-Only Rootfs Workaround

Because the root filesystem resets on reboot, enabling services requires writing into the base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures [systemd](/glossary#systemd) enablement symlinks persist in the base image across reboots.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |
| Samba (smbd) | 139/445 | SMB |

### Systemd Units

- **`ee-kanban-web.service`** — Python 3 `http.server` on port 8088, user `maynard`, working directory `/srv/ee-workspace/web`, `Restart=always`, `WantedBy=multi-user.target`.
- **`docker.service`** — Standard Docker daemon, enabled via `overlayroot-chroot`.
- **`smbd.service`** — Samba daemon, enabled via `overlayroot-chroot`.

### Deployment Sequence

1. **USB quirk fix** (`fix_sandbox_usb_quirk.yml`) — patches `cmdline.txt`, reboots.
2. **Immutable root setup** (`sandbox-immutable.yml`) — installs overlayroot, configures tmpfs, rebuilds initramfs.
3. **SSD provisioning** (`setup_sandbox_ssd.yml`) — formats, mounts, persists fstab entry.
4. **Service enablement** (`enable_sandbox_services.yml`) — enables Docker and Samba in base image, starts them, launches Kanban compose stack.
5. **Application deployment** (`deploy_ee_kanban_sandbox.yml` or `sandbox_nginx.yml`) — configures Samba share and web server as needed.

### Drift & Remediation

The current `drift: present` status means the defined state (roles, services) does not match detected reality. Running the full playbook suite in order should reconcile the node. If the node remains unreachable, verify network connectivity and SSH access before attempting deployments.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code changes. |
| **tmpfs** | Temporary file system — a filesystem that lives in RAM, offering fast reads/writes but losing data on power-off. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, enabling immutable OS configurations. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot, before the real root filesystem is mounted. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB-connected SSDs may not support it reliably. |
| **SMB / Samba** | Server Message Block protocol / Samba — the Linux implementation of SMB file sharing, allowing other machines to access directories over the network. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **drift** | A state where the defined (desired) configuration differs from the detected (actual) state of a node. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **Docker** | A platform for running applications in isolated containers, each with its own filesystem, networking, and process space. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:27 AM EST.*
