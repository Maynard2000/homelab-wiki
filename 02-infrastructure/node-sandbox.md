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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format USB SSD, mount at `/mnt/ssd` |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk, reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba persistently |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | Native, share `ee-workspace` |
| Docker | — | Native, compose-managed |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` only, with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Overlayroot Configuration

The file `/etc/overlayroot.conf` is managed by `sandbox-immutable.yml`:

```
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After any change, `update-initramfs -u` rebuilds the initramfs so the overlay hook activates at boot. To persist changes to the base image (e.g., enabling a systemd service), you must use `overlayroot-chroot` to write into the underlying read-only layer — this is how `enable_sandbox_services.yml` enables Docker and Samba across reboots.

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads [overlayroot](/glossary#overlayroot) hook → mounts [tmpfs](/glossary#tmpfs) overlay on root.
2. **Kernel** reads `/boot/firmware/cmdline.txt` including `usb-storage.quirks=174c:55aa:u`.
3. **fstab** (persisted via `overlayroot-chroot`) mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services ([Docker](/glossary#docker), smbd, ee-kanban-web).

### Key Deployment Patterns

**Persisting services across reboots** requires writing into the base image:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

**USB quirk application** uses an idempotent regex replace on `cmdline.txt`, prepending the quirk only if not already present, followed by a reboot with a 120-second timeout.

**Docker workloads** (Nginx, Kanban) are deployed via `community.docker.docker_container` or `docker compose up -d` from `/mnt/ssd/ee-kanban`, ensuring container state survives on the persistent SSD.

### Drift & Remediation

Since `detected: unreachable` with `drift: present`, the node needs to be brought online and a discovery pass run to reconcile defined roles against actual state. No services are currently detected, so all defined configurations may need re-application after connectivity is restored.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents vanish on reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root |
| **TRIM** | A command that tells an SSD which blocks are no longer in use, enabling garbage collection |
| **fstab** | Filesystem table — `/etc/fstab` defines which devices mount where at boot |
| **systemd** | The default init system and service manager on modern Linux distributions |
| **SMB/smbd** | Server Message Block protocol / Samba daemon — Windows-compatible file sharing on Linux |
| **drift** | The difference between defined (desired) state and detected (actual) state in infrastructure |
| **idempotent** | An operation that produces the same result whether run once or multiple times |
| **compose** | Docker Compose — a tool for defining and running multi-container applications via YAML |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:14 AM EST.*
