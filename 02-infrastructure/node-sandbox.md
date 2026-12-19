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
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban Web | 8088 | systemd + Python HTTP |
| Samba (`smbd`) | 445 | Native service |
| Docker | — | Native service |

The Nginx container runs `nginx:alpine`, maps host port 8088 to container port 80, and uses an `unless-stopped` restart policy. The EE Kanban web service is a lightweight `python3 -m http.server` on port 8088, serving static HTML from `/srv/ee-workspace/web`.

### Samba Share

A Samba share named `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Overlayroot-Chroot Pattern

Because the root filesystem is read-only, enabling services and persisting fstab entries requires writing into the **base image** via `overlayroot-chroot`. The `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` playbooks both use this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures systemd unit symlinks and fstab entries survive reboots by modifying the underlying SD-card image rather than the ephemeral overlay.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted in the base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format SSD, mount, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable Docker/Samba via chroot, start services |
| 5 | `sandbox_nginx.yml` | Pull & run Nginx container, verify HTTP 200 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba, deploy Kanban web service |

### Systemd Units

The `ee-kanban-web.service` unit runs as user `maynard`, executes `/usr/bin/python3 -m http.server 8088` from `/srv/ee-workspace/web`, and uses `Restart=always` for resilience. It is enabled via `WantedBy=multi-user.target`.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML's service list, indicating they are managed ad-hoc through playbooks rather than tracked in the infrastructure profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | Filesystem table (`/etc/fstab`) — lists devices and mount points to be mounted at boot. |
| **SMB / Samba** | Server Message Block protocol; Samba is the open-source implementation for file sharing on Linux. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines over SSH. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable configuration files. |
| **UD** | In model filenames, "Unsloth Dynamic" — a quantization method that selectively preserves precision. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:27 AM EST.*
