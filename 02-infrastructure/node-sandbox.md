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
| Nginx (`nginx_sandbox`) | `8088` | Docker container |
| EE Kanban web | `8088` | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native service |
| Docker | — | Native service |

The Nginx container runs `nginx:alpine`, mapping host port `8088` to container port `80`, with a restart policy of `unless-stopped`. The EE Kanban web service serves static HTML from `/srv/ee-workspace/web` via Python's built-in HTTP server on port `8088`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured for user `maynard`:

- **Path:** `/srv/ee-workspace`
- **Access:** writable, non-guest, forced user `maynard`
- **Permissions:** create mask `0664`, directory mask `0775`

### Docker & Service Persistence

Because the root is read-only, Docker and Samba are enabled inside the persistent overlay using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the systemd enable symlinks into the base image layer so services survive reboots. The `ee-kanban` Docker Compose stack is launched from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service`, `smbd.service`, and `ee-kanban-web.service`.

### Key systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web` | `/etc/systemd/system/ee-kanban-web.service` | `multi-user.target` |
| `docker` | System default | `multi-user.target` |
| `smbd` | System default | `multi-user.target` |

The `ee-kanban-web` unit runs as user `maynard`, executes `python3 -m http.server 8088` from the workspace web directory, and is configured with `Restart=always`.

### Ansible Execution Order

When provisioning from scratch, playbooks should be applied in this sequence:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `sandbox-immutable.yml` — overlayroot + initramfs rebuild
3. `setup_sandbox_ssd.yml` — format, mount, persist fstab
4. `enable_sandbox_services.yml` — Docker & Samba enablement
5. `sandbox_nginx.yml` — Nginx container deployment
6. `deploy_ee_kanban_sandbox.yml` — Samba share + Kanban web

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles are detected, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML's service list; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Data is lost on reboot. Used here as the writable overlay layer. |
| **overlayroot** | A Debian package that layers a writable overlay (tmpfs or disk) on top of a read-only root filesystem. Changes vanish on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory by the kernel at boot, before the real root is mounted. overlayroot hooks in here. |
| **USB quirk** | A kernel flag that forces specific USB devices to use a particular driver or behavior, bypassing auto-detection issues. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, useful over USB where TRIM may not be supported. |
| **fstab** | `/etc/fstab` — the system file that defines how disk partitions are mounted at boot. |
| **systemd** | The init system and service manager for modern Linux. Manages startup, dependencies, and restart policies for services. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Samba (smbd)** | A free software implementation of SMB/CIFS networking protocols, allowing Linux to share files with Windows and other systems. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying software. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means perfect alignment. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files (here, Ansible playbooks). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:16 PM EST.*
