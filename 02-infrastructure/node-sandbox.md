# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI sandbox environment. Its defining architectural characteristic is an **immutable root filesystem** — all changes to the base OS are ephemeral and reset on reboot. This makes it ideal for testing Ansible playbooks, validating container deployments, and experimenting with services without risking permanent configuration drift.

The node runs **overlayroot** in tmpfs mode (`tmpfs:size=1536m`), meaning the root filesystem is a RAM-backed overlay on top of a read-only base image. Persistent data lives on an externally attached USB SSD mounted at `/mnt/ssd`. This separation of ephemeral OS state from persistent storage is the core design principle.

### Roles

| Role | Description |
|------|-------------|
| `staging-worker` | Pre-production testing target |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable OS environment |

The node is registered, active, and shows **zero drift** between defined and detected state. No LLM models are loaded — this is not an inference node.

---

## Configuration & Components

### Immutable Root Filesystem

The `sandbox-immutable.yml` playbook installs the `overlayroot` package and writes `/etc/overlayroot.conf`:

```ini
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After configuration, `update-initramfs -u` rebuilds the initramfs so the overlayroot hook activates at boot. To update the base OS, you must temporarily disable the overlay (`-e overlay_mode=disabled`), reboot, apply patches, then re-enable.

### USB SSD Storage

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles formatting, mounting, and persisting the fstab entry inside the read-only rootfs via `overlayroot-chroot`. Mount options are `defaults,noatime,nofail`.

A companion playbook `fix_sandbox_usb_quirk.yml` adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to resolve a USB enumeration issue with this specific ASMedia bridge, followed by an automatic reboot.

### Services & Containers

The `enable_sandbox_services.yml` playbook enables Docker and Samba inside the overlay using `overlayroot-chroot`, then starts them. Docker Compose stacks (e.g., `ee-kanban`) are launched from `/mnt/ssd`.

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard`) and deploys a static web server via a systemd unit (`ee-kanban-web.service`) running `python3 -m http.server` on port **8088**.

The `sandbox_nginx.yml` playbook deploys an Nginx Alpine container (`nginx_sandbox`) mapping host port **8088** to container port 80, with a health-check loop verifying HTTP 200.

### Key Ports

| Service | Port | Protocol |
|---------|------|----------|
| EE Kanban Web | 8088 | HTTP |
| Nginx (container) | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

---

## Deployment & Wiring

### Playbook Execution Order

| Order | Playbook | Purpose |
|-------|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | USB quirk + reboot |
| 2 | `setup_sandbox_ssd.yml` | Format & mount SSD |
| 3 | `sandbox-immutable.yml` | Enable overlayroot |
| 4 | `enable_sandbox_services.yml` | Docker & Samba |
| 5 | `deploy_ee_kanban_sandbox.yml` | Kanban app |

All playbooks target `hosts: sandbox` with `become: true`. The IaC repository lives at `~/homelab-iac`.

### Systemd Units

The `ee-kanban-web.service` unit runs as user `maynard`, working directory `/srv/ee-workspace/web`, with `Restart=always` and `WantedBy=multi-user.target`. Handlers trigger `daemon_reload` and service restart on change.

### Overlayroot-Chroot Pattern

Because the root filesystem is read-only at runtime, persistent system changes (enabling services, writing fstab entries) must be applied inside the overlay using:

```bash
overlayroot-chroot /bin/bash -c '<command>'
```

This writes changes into the tmpfs layer that persists until reboot. For permanent base-image changes, disable the overlay, reboot, modify, then re-enable.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Linux mechanism that mounts a read-only root filesystem with a writable RAM-based overlay on top; all writes are lost on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM); data disappears on power loss or reboot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem (e.g., mounting drivers, hooks). |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **SMB / Samba** | Server Message Block protocol; Samba is the open-source implementation allowing file sharing between Linux and Windows systems. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **fstab** | `/etc/fstab` — configuration file listing filesystems to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **drift** | The difference between defined (desired) state and detected (actual) state of a node. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **USB quirk** | A kernel flag that overrides default USB device behavior to work around hardware bugs or enumeration issues. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:16 PM EST.*
