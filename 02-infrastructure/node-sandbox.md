# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

### Immutable Root via Overlayroot

The root filesystem runs in **tmpfs overlay mode** (`tmpfs:size=1536m`). A read-only base image sits on the SD card, and a writable RAM-backed overlay is layered on top at boot. Any writes — package installs, config edits, file creation — vanish on reboot. To update the base OS, you disable the overlay (`-e overlay_mode=disabled`), reboot, patch, then re-enable it. The `overlayroot` package installs a hook into the initramfs so the overlay is active from the earliest boot stage.

### Persistent Storage: USB SSD

Because the root is ephemeral, persistent data lives on an externally attached USB [SSD](#learning-corner):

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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has no active discovery agent reporting back.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Key Configuration Details

**Overlayroot** (`/etc/overlayroot.conf`): The file sets `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`. After any change, `update-initramfs -u` rebuilds the initramfs so the overlay hook activates at boot.

**SSD Persistence** (`setup_sandbox_ssd.yml`): Because the root is read-only, fstab entries and mount directories must be written *inside* the overlay's persistent layer using `overlayroot-chroot`. The playbook formats `/dev/sda1` as ext4 with label `ee-ssd`, mounts it at `/mnt/ssd`, then persists the fstab line via chroot.

**Service Enablement** (`enable_sandbox_services.yml`): Docker and Samba are enabled inside the overlay using `overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'`. This ensures they survive reboots within the overlay's persistence model.

**EE Kanban Deployment** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and deploys a systemd-managed Python HTTP server (`ee-kanban-web.service`) on port **8088** serving static Kanban HTML from `/srv/ee-workspace/web`.

**Nginx Container** (`sandbox_nginx.yml`): Runs `nginx:alpine` in Docker, mapping host port **8088** to container port 80. The playbook verifies HTTP 200 response with retries before reporting success.

---

## Deployment & Wiring

### Port Map

| Service | Port | Protocol |
|---|---|---|
| ee-kanban-web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both the Kanban web server and Nginx container target port 8088. Only one can bind at a time — ensure they are not run simultaneously.

### Systemd Units

| Unit | Type | Description |
|---|---|---|
| `ee-kanban-web.service` | simple | Python3 HTTP server on 8088 |
| `docker.service` | — | Container runtime |
| `smbd.service` | — | Samba file sharing |

The `ee-kanban-web` unit runs as user `maynard`, uses `Restart=always`, and is enabled via `WantedBy=multi-user.target`.

### Deployment Order

1. **USB quirk** — apply kernel parameter, reboot
2. **[SSD](/glossary#ssd) setup** — format, mount, persist [fstab](/glossary#fstab)
3. **Immutable root** — install [overlayroot](/glossary#overlayroot), rebuild [initramfs](/glossary#initramfs), reboot
4. **Services** — enable Docker/Samba via `overlayroot-chroot`
5. **Workloads** — deploy [Kanban](/glossary#kanban) or Nginx as needed

### Drift & Remediation

With `drift: present` and `detected: unreachable`, the node requires manual intervention or a discovery refresh to reconcile defined state with reality. Once online, re-running the playbooks in order above will restore the full stack.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem; contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points for automatic mounting at boot. |
| **SMB** | Server Message Block — a network file-sharing protocol used by Samba. |
| **Samba / smbd** | Software providing SMB/CIFS file sharing on Linux; `smbd` is the daemon process. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **DRIFT** | The difference between *defined* (intended) state and *detected* (actual) state in the homelab inventory. |
| **chroot** | Change Root — temporarily altering the apparent root directory for a process, used here to write to the overlay's persistent layer. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote systems over SSH. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:45 PM EST.*
