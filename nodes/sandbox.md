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
- **To update base OS:** Run with `-e overlay_mode=disabled`, reboot, patch, then re-enable

**Persisting changes across reboots:** Because the root is ephemeral, any service that must survive reboots needs its configuration baked into the base image or persisted via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the systemd enable symlinks into the *underlying* read-only rootfs, not the volatile overlay.

---

## USB SSD Setup

The node uses an external USB SSD for persistent data. The `setup_sandbox_ssd.yml` playbook handles the full lifecycle:

1. **Format** `/dev/sda1` as ext4 with label `ee-ssd` (nodiscard for USB longevity)
2. **Mount** to `/mnt/ssd` with `noatime,nofail` options
3. **Persist** the fstab entry inside the read-only rootfs via `overlayroot-chroot`

A companion playbook `fix_sandbox_usb_quirk.yml` adds a kernel USB quirk (`usb-storage.quirks=174c:55aa:u`) to `/boot/firmware/cmdline.txt` to ensure the ASMedia bridge is recognized reliably, then reboots to apply.

---

## Deployed Services

### Docker & Samba

The `enable_sandbox_services.yml` playbook enables two core services:

- **Docker** — container runtime for prototyping workloads
- **Samba (smbd)** — file sharing for workspace access

Both are enabled inside the persistent rootfs and started immediately in the active overlay.

### EE Kanban Web Server

The `deploy_ee_kanban_sandbox.yml` playbook deploys a lightweight static web server for Kanban board HTML:

- **Samba share:** `[ee-workspace]` at `/srv/ee-workspace`, authenticated as user `maynard`, writable
- **Web service:** `ee-kanban-web.service` (systemd unit) runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`
- **Port:** `8088`

### Nginx Container

The `sandbox_nginx.yml` playbook deploys a containerized Nginx for reverse-proxy or static-content testing:

- **Image:** `nginx:alpine`
- **Container name:** `nginx_sandbox`
- **Port mapping:** `8088:80` (host:container)
- **Restart policy:** `unless-stopped`
- **Verification:** Playbook polls `http://<host>:8088` until HTTP 200

> **Note:** Both the Kanban web server and Nginx container bind port `8088`. Only one can run at a time—stop the other before deploying.

---

## Ansible Playbook Inventory

| Playbook | Purpose |
|----------|---------|
| `sandbox-immutable.yml` | Configure tmpfs overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk + reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba persistently |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Containerized Nginx deployment |

All playbooks target `hosts: sandbox` with `become: true` (root privileges).

---

## Data Flow & Network

- **SSH access:** Standard port 22 via `192.168.1.99`
- **SMB:** Port 445 (smbd) for `/srv/ee-workspace` share
- **HTTP:** Port 8088 for Kanban or Nginx (mutually exclusive)
- **Docker:** Containers run on the host network or bridge; no formal port registry in `profile_infra.yaml`

The node has no formally registered services in `profile_infra.yaml`—it is intentionally unmanaged at the profile level, serving as a scratch pad rather than a production endpoint.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | All sandbox configs are declarative Ansible playbooks in `homelab-iac`, not manual SSH edits |
| **SSD** | Solid-State Drive | The USB SSD at `/mnt/ssd` provides persistent storage that survives the immutable root's reboot-wipe cycle |
| **SMB** | Server Message Block | Protocol used by Samba for file sharing; enables `maynard` to access workspace files from other machines |
| **eMMC** | embedded MultiMediaCard | The Pi's onboard 7.4G flash storage—small, so persistent data goes to the USB SSD instead |
| **zram** | Compressed RAM block device | Provides swap-like memory compression; useful on a Pi with limited RAM |
| **NUMA** | Non-Uniform Memory Access | Memory architecture detail; on the Pi 4 all 4 cores share a single memory controller (NUMA node0) |
| **ext4** | Fourth Extended Filesystem | The journaling filesystem used on the USB SSD—reliable and widely supported on Linux |
| **fstab** | Filesystem Table | `/etc/fstab` tells Linux which devices to mount at boot; persisted via `overlayroot-chroot` |
| **CI/CD** | Continuous Integration / Continuous Deployment | The `ci-sandbox` role means this node validates pipelines before production promotion |
| **tmpfs** | Temporary Filesystem (in RAM) | The overlay mode—writes

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:31 AM EST.*
