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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its initial registration cycle.

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Installs overlayroot, writes `/etc/overlayroot.conf`, rebuilds initramfs |
| `setup_sandbox_ssd.yml` | Formats USB SSD as ext4, mounts at `/mnt/ssd`, persists fstab via `overlayroot-chroot` |
| `fix_sandbox_usb_quirk.yml` | Injects USB quirk into `cmdline.txt`, reboots to apply |
| `enable_sandbox_services.yml` | Enables Docker and Samba inside the overlay, starts `ee-kanban` container |
| `sandbox_nginx.yml` | Deploys Nginx Alpine container on port 8088, verifies HTTP 200 |
| `deploy_ee_kanban_sandbox.yml` | Configures authenticated Samba share and static web server on port 8088 |

### Key Design Decisions

**Overlay-aware persistence.** Because the root filesystem resets on reboot, any configuration that must survive — fstab entries, systemd unit enables, Docker service activation — is written through `overlayroot-chroot`, which modifies the *base* image rather than the ephemeral overlay. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

**Samba share for workspace.** The `deploy_ee_kanban_sandbox.yml` playbook creates an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

**Static web server.** A lightweight Python `http.server` runs as a systemd unit (`ee-kanban-web.service`) serving Kanban HTML from `/srv/ee-workspace/web` on port **8088**. The Nginx container playbook also targets port 8088, suggesting these are alternative deployments for the same role.

### Services Defined

| Service | Port | Type |
|---|---|---|
| `ee-kanban-web` | 8088 | systemd (Python http.server) |
| `nginx_sandbox` | 8088 | Docker container (`nginx:alpine`) |
| `smbd` | 445 | systemd (Samba daemon) |
| `docker` | — | systemd (container runtime) |

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted in the base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd` with `noatime,nofail`.
4. **systemd** starts enabled services: `docker`, `smbd`, and `ee-kanban-web`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8088 | Kanban web / Nginx | HTTP |
| 445 | Samba (smbd) | SMB |

### Applying Changes

Because the root is immutable, all playbook runs that modify system state must either:

- Use `overlayroot-chroot` to write to the persistent base image, or
- Accept that changes are ephemeral and will vanish on reboot.

The `sandbox-immutable.yml` playbook accepts an `overlay_mode` variable. To patch the base OS:

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, apply patches
ansible-playbook sandbox-immutable.yml -e overlay_mode=tmpfs:size=1536m
```

### Drift & Remediation

The current `drift: present` status means the defined state (roles, services) does not match detected reality. Running the full playbook suite — `sandbox-immutable.yml` → `fix_sandbox_usb_quirk.yml` → `setup_sandbox_ssd.yml` → `enable_sandbox_services.yml` → `deploy_ee_kanban_sandbox.yml` — should reconcile the node to its intended configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | File System Table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **SMB / Samba** | Server Message Block protocol; Samba is the open-source implementation allowing Linux to share files with Windows and other SMB clients. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **drift** | A state where the *defined* (desired) configuration differs from the *detected* (actual) state of a node. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote systems over SSH. |
| **nofail** | A mount option that prevents boot failure if the device is unavailable. |
| **noatime** | A mount option that

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:30 AM EST.*
