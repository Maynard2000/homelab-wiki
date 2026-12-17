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

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlay |

> **Note:** Both Nginx and the Kanban web server bind to port 8088. Only one can be active at a time; they serve different purposes and should not run simultaneously.

### Samba Share: `ee-workspace`

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. File masks are set to `0664` (files) and `0775` (directories). The share is browseable but not guest-accessible.

### Docker & Overlayroot Interaction

Because the root filesystem is read-only, enabling services requires writing inside the overlay's persistent layer using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures systemd unit symlinks survive the next reboot's overlay reset. The same technique is used in `setup_sandbox_ssd.yml` to persist the `/etc/fstab` entry for the USB SSD.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via overlay) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, and `ee-kanban-web`.

### Key systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `/etc/systemd/system/` | `deploy_ee_kanban_sandbox.yml` |
| `docker.service` | system default | `enable_sandbox_services.yml` |
| `smbd.service` | system default | `enable_sandbox_services.yml` |

The `ee-kanban-web.service` runs `python3 -m http.server 8088` from `/srv/ee-workspace/web` under user `maynard`, with `Restart=always` for resilience.

### Applying Changes

Since the root is ephemeral, all persistent changes must be written through `overlayroot-chroot` or stored on `/mnt/ssd`. The standard workflow for base OS updates:

```bash
# Disable overlay, reboot, patch, re-enable
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# ... reboot, apply patches manually ...
ansible-playbook sandbox-immutable.yml
```

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and no future roles are planned. The node is fully converged.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **DRIFT** | The difference between *defined* (intended) state and *detected* (actual) state of a node. Zero drift means perfect convergence. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **initramfs** | Initial RAM Filesystem — a small filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative code (here, Ansible playbooks). |
| **overlayroot** | A Debian/Ubuntu package that mounts a read-only root filesystem with a writable RAM overlay on top, discarding all changes on reboot. |
| **overlayroot-chroot** | A command that lets you write into the persistent overlay layer, making changes that survive reboots. |
| **Samba / smbd** | A service that lets Linux share files over the network using the SMB/CIFS protocol (Windows file-sharing standard). |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem. Data is fast but lost on reboot. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, helping maintain performance. Disabled here (`nodiscard`) because USB-connected SSDs may not support it reliably. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or driver issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:27 PM EST.*
