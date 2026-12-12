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

**Persisting changes across reboots:** Because the root is ephemeral, any service or config that must survive a reboot is written into the **base image** via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This is used in `enable_sandbox_services.yml` to bake Docker and Samba into the persistent layer.

---

## USB SSD Setup

The `setup_sandbox_ssd.yml` playbook provisions an external USB SSD for persistent data:

- **Device:** `/dev/sda1` formatted as ext4 with label `ee-ssd` (nodiscard for USB reliability)
- **Mount point:** `/mnt/ssd` with `defaults,noatime,nofail`
- **Persistence:** fstab entry written into the base image via `overlayroot-chroot`

A companion playbook `fix_sandbox_usb_quirk.yml` adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to force the ASMedia USB bridge into UAS mode, then reboots to apply.

---

## Deployed Services

### Docker & Samba (`enable_sandbox_services.yml`)

Enables and starts two core services inside the overlayroot base image:

- **Docker** — container runtime for prototyping workloads
- **Samba (smbd)** — file sharing for workspace access

Also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Kanban Web Server & Samba Share (`deploy_ee_kanban_sandbox.yml`)

Deploys an authenticated Samba share and a static web server for the EE Kanban board:

- **Samba share:** `[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only, writable
- **Web server:** systemd unit `ee-kanban-web.service` running `python3 -m http.server` on port **8088**, serving from `/srv/ee-workspace/web`
- **Handlers:** Restarts `smbd` and reloads/starts `ee-kanban-web` on config change

### Nginx Container (`sandbox_nginx.yml`)

A test deployment of Nginx via Docker:

- **Image:** `nginx:alpine` (ARM64-compatible)
- **Port mapping:** host **8088** → container **80**
- **Restart policy:** `unless-stopped`
- **Verification:** Ansible waits for HTTP 200 on port 8088 with 10 retries

> **Note:** Port 8088 is shared between the Kanban web server and the Nginx test container—only one can bind at a time. The Nginx playbook is a validation exercise, not a permanent service.

---

## Ansible Playbook Map

| Playbook | Purpose |
|----------|---------|
| `sandbox-immutable.yml` | Configure tmpfs overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | USB quirk + reboot |
| `enable_sandbox_services.yml` | Enable Docker, Samba, Kanban |
| `deploy_ee_kanban_sandbox.yml` | Samba share + web server |
| `sandbox_nginx.yml` | Nginx container test |

All playbooks target `hosts: sandbox` with `become: true` and live in `~/homelab-iac/playbooks/`.

---

## Data Flow Summary

1. **Boot** → initramfs activates overlayroot → root is tmpfs (1536 MB)
2. **fstab** mounts `/mnt/ssd` (USB SSD) from the persistent base image
3. **systemd** starts Docker and Samba (enabled in base image)
4. **Docker Compose** launches Kanban stack from `/mnt/ssd/ee-kanban`
5. **Samba** exposes `/srv/ee-workspace` to `maynard` over the network
6. **Web server** serves Kanban HTML on port 8088

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | All sandbox configs are declarative Ansible playbooks in `homelab-iac` |
| **CI/CD** | Continuous Integration / Continuous Deployment | Sandbox role as `ci-sandbox` for pipeline validation |
| **SSD** | Solid-State Drive | External USB SSD provides persistent storage on an otherwise ephemeral node |
| **USB** | Universal Serial Bus | SSD connects via USB; quirk needed for reliable ASMedia bridge |
| **UAS** | USB Attached SCSI | Kernel quirk forces UAS mode for the ASMedia 174c:55aa bridge |
| **eMMC** | embedded MultiMediaCard | Onboard 7.4G flash storage on the Pi 4 |
| **RAM** | Random-Access Memory | tmpfs overlay uses RAM for the writable layer |
| **fstab** | File System Table | `/etc/fstab` entry persists the SSD mount across reboots |
| **SMB** | Server Message Block | Protocol behind Samba file sharing |
| **HTTP** | HyperText Transfer Protocol | Web server and Nginx verification use HTTP status codes |
| **YAML** | Yet Another Markup Language | Format for all Ansible playbooks and inventory files |
| **ARM64** | 64-bit ARM Architecture | Pi 4 is aarch64; container images must match |
| **NUMA

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:17 PM EST.*
