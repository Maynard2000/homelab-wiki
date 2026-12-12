# Node Deep-Dive: sandbox

## Overview

`sandbox` is a dedicated staging and experimentation node in the homelab. It serves as a safe playground for prototyping containers, testing Ansible playbooks, and validating configurations before promoting them to production nodes like `agx-orin` or `maynard-Z170N-Gaming-5`. Its defining feature is an **immutable root filesystem** backed by `overlayroot`—every reboot wipes all changes, making it ideal for disposable, reproducible experiments.

---

## Hardware & Identity

| Property | Value |
|----------|-------|
| Node | `sandbox` (`192.168.1.99`) |
| Model | Raspberry Pi 4 Model B Rev 1.5 |
| Architecture | aarch64 (ARM64) |
| CPU | Cortex-A72, 4 cores @ 1800 MHz |
| Network | eth0 @ 1000 Mb/s (`bcmgenet`) |
| Storage | 7.4G eMMC (`mmcblk0`) + zram0 |
| Probed | 2026-12-10T06:30:42Z |

**Key Constraint:** Always verify container images support `linux/arm64` before deploying here.

---

## Role in the Homelab

| Role | Purpose |
|------|---------|
| `staging-worker` | Pre-production testing ground |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable overlayroot node |

**Status:** Active, no drift detected. No services formally defined in `profile_infra.yaml`—this node operates as an ad-hoc experimentation target.

---

## Immutable Root

The `sandbox-immutable.yml` playbook configures the node's root filesystem as a **tmpfs overlay**, meaning all writes go to RAM and are discarded on reboot. This makes the node self-healing and ideal for testing.

**How it works:**

- **Package:** `overlayroot` (installed via apt)
- **Config:** `/etc/overlayroot.conf` sets `overlayroot="tmpfs:size=1536m"`
- **Initramfs:** Rebuilt with `update-initramfs -u` so the overlay hook activates at boot
- **To update base OS:** Run the playbook with `-e overlay_mode=disabled`, reboot, patch, then re-enable

**Persisting changes across reboots:** Because the root is wiped, any service that must survive a reboot requires writing into the overlay's persistent layer via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

---

## USB SSD & Persistent Storage

The node uses a USB-attached SSD for data that must survive reboots. Two playbooks manage this:

### `fix_sandbox_usb_quirk.yml`

Adds a kernel quirk (`usb-storage.quirks=174c:55aa:u`) to `/boot/firmware/cmdline.txt` so the ASMedia USB bridge is recognized reliably, then reboots.

### `setup_sandbox_ssd.yml`

| Step | Action |
|------|--------|
| Format | `/dev/sda1` → ext4, label `ee-ssd`, `nodiscard` |
| Mount | `/mnt/ssd` with `noatime,nofail` |
| Persist | fstab entry written via `overlayroot-chroot` |

The SSD at `/mnt/ssd` is the **only** writable persistent location on this node.

---

## Deployed Services

### Docker & Samba (`enable_sandbox_services.yml`)

Enables `docker.service` and `smbd.service` inside the persistent overlay layer, then starts them immediately. Docker is used for container experiments; Samba provides file sharing.

### Nginx Container (`sandbox_nginx.yml`)

Deploys an `nginx:alpine` container mapped to **port 8088** on the host. The playbook:

1. Ensures Docker is installed and `maynard` is in the `docker` group
2. Pulls and starts the container with `restart_policy: unless-stopped`
3. Verifies HTTP 200 on `192.168.1.99:8088` with retries

### EE Kanban Web + Samba Share (`deploy_ee_kanban_sandbox.yml`)

Sets up an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only) and a **systemd static web service** (`ee-kanban-web.service`) serving Kanban HTML via Python's `http.server` on **port 8088**.

> **Note:** Both Nginx and EE Kanban target port 8088—they cannot run simultaneously.

---

## Ansible Playbook Map

| Playbook | Purpose |
|----------|---------|
| `sandbox-immutable.yml` | Configure tmpfs overlayroot |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for SSD |
| `setup_sandbox_ssd.yml` | Format, mount, persist SSD |
| `enable_sandbox_services.yml` | Enable Docker + Samba persistently |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

All playbooks target `hosts: sandbox` with `become: true`. The inventory connection must be SSH (never `local`) per lessons learned.

---

## Data Flow Summary

```
eMMC (read-only base)
  └─ overlayroot tmpfs (1536 MB, wiped on reboot)
       └─ /mnt/ssd (USB SSD, ext4, persistent)
            └─ /mnt/ssd/ee-kanban (docker compose)
            └─ /srv/ee-workspace (Samba share)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | All sandbox configs live in `homelab-iac` repo as Ansible playbooks—no manual changes |
| **eMMC** | embedded MultiMediaCard | The Pi's onboard 7.4G storage; serves as the read-only base image |
| **tmpfs** | Temporary File System | RAM-backed filesystem used by overlayroot; fast but volatile |
| **fstab** | Filesystem Table | `/etc/fstab` tells Linux what to mount at boot; must be persisted via overlayroot-chroot |
| **SMB** | Server Message Block | Protocol behind Samba file sharing on the sandbox |
| **SSD** | Solid-State Drive | USB-attached persistent storage at `/mnt/ssd` |
| **NUMA** | Non-Uniform Memory Access | Listed in CPU topology; not relevant on Pi (single NUMA domain) but good to recognize |
| **CI/CD** | Continuous Integration / Continuous Deployment | Sandbox acts as a CI validation target before production promotion |
| **SSH** | Secure Shell | Required connection method for Ansible against sandbox (never `local`) |
| **HTTP** | HyperText Transfer Protocol | Used for health-check verification of deployed web services |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:21 PM EST.*
