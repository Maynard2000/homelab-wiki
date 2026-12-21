# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](/glossary#ci-cd) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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

### Key Services & Ports

| Service | Port | Type |
|---|---|---|
| Samba (`smbd`) | 445 | File share |
| EE Kanban Web | 8088 | Python `http.server` |
| Nginx (Docker) | 8088 | Container `nginx:alpine` |

The Kanban web service runs as a systemd unit (`ee-kanban-web.service`) under user `maynard`, serving static HTML from `/srv/ee-workspace/web`. The Nginx container maps host port 8088 to container port 80. Both services target port 8088, so they are mutually exclusive — deploy one or the other depending on the workload.

### Samba Share

The `ee-workspace` share is configured in `/etc/samba/smb.conf` via an Ansible-managed block. It points to `/srv/ee-workspace`, requires authentication as user `maynard`, and enforces `0664`/`0775` masks for files and directories.

### Working Inside the Immutable Root

Because the root filesystem is read-only, persistent configuration changes (fstab entries, systemd enables) must be written into the **base image** using `overlayroot-chroot`. This command drops into a chroot of the underlying SD card filesystem, bypassing the tmpfs overlay. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted in the base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and any enabled units.

### Deployment Order

When provisioning a fresh sandbox, run playbooks in this sequence:

1. `fix_sandbox_usb_quirk.yml` — apply kernel quirk, reboot
2. `sandbox-immutable.yml` — install overlayroot, reboot
3. `setup_sandbox_ssd.yml` — format and mount SSD, persist fstab
4. `enable_sandbox_services.yml` — enable Docker and Samba
5. Workload playbooks (`deploy_ee_kanban_sandbox.yml` or `sandbox_nginx.yml`)

### Network Access

The node is reachable via [SSH](/glossary#ssh) on its inventory-defined port. No Tailscale route advertisement is configured for this node in the current playbooks — it relies on LAN access or manual tunneling.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the base image immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB bridges often don't support it reliably. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba (smbd)** | Software that lets Linux share files over SMB/CIFS, the protocol used by Windows and macOS for network file sharing. |
| **chroot** | Change root — temporarily changing the apparent root directory for a process, here used to write to the base SD card image. |
| **drift** | A mismatch between the operator-defined desired state and the machine-detected actual state, indicating configuration divergence. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:54 PM EST.*
