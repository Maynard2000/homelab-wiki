# Node Deep-Dive: sandbox

## Overview

`sandbox` is a dedicated staging and CI experimentation node in the homelab. It serves as a safe playground for prototyping containers, testing Ansible playbooks, and validating configurations before promoting them to production nodes like `agx-orin` or `maynard-Z170N-Gaming-5`. Its defining feature is an **immutable root filesystem** backed by `overlayroot`—every reboot wipes all changes, making it ideal for disposable, reproducible experiments.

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
- **Reset:** A simple reboot restores the node to its clean base image

**Persisting changes:** To make a change survive reboots, you must use `overlayroot-chroot` to write into the underlying base image (see services below).

---

## USB SSD Setup

The `setup_sandbox_ssd.yml` playbook provisions an external USB SSD for persistent storage:

- **Device:** `/dev/sda1` formatted as ext4 with label `ee-ssd` (nodiscard for USB longevity)
- **Mount point:** `/mnt/ssd` with `defaults,noatime,nofail`
- **Persistence:** The fstab entry is written into the base image via `overlayroot-chroot` so it survives reboots

A companion playbook `fix_sandbox_usb_quirk.yml` adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to force the ASMedia USB bridge into USB mass-storage mode, then reboots to apply.

---

## Deployed Services

### Docker & Samba (Persistent)

The `enable_sandbox_services.yml` playbook enables Docker and Samba inside the read-only rootfs using `overlayroot-chroot`, then starts both services:

- **Docker** (`docker.service`) — container runtime
- **Samba** (`smbd.service`) — file sharing daemon

### EE Kanban Web Server

The `deploy_ee_kanban_sandbox.yml` playbook sets up two components:

- **Samba share** `[ee-workspace]` at `/srv/ee-workspace`, authenticated for user `maynard`
- **Static web server** via a systemd unit `ee-kanban-web.service` running `python3 -m http.server` on port **8088**, serving from `/srv/ee-workspace/web`

### Nginx Container

The `sandbox_nginx.yml` playbook deploys an Nginx container (`nginx:alpine`) with host port **8088** mapped to container port **80**. It also ensures Docker is installed, adds user `maynard` to the `docker` group, and verifies the container responds with HTTP 200.

> **Note:** Both the Kanban web server and Nginx container target port 8088—they cannot run simultaneously.

---

## Ansible Playbook Inventory

| Playbook | Purpose |
|----------|---------|
| `sandbox-immutable.yml` | Configure tmpfs overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | USB quirk + reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba persistently |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| `sandbox_nginx.yml` | Nginx container deployment |

All playbooks target `hosts: sandbox` with `become: true` (sudo).

---

## Data Flow & Wiring

```
[Operator Workstation]
        │ SSH (Ansible)
        ▼
  sandbox (192.168.1.99)
        │
        ├── overlayroot (tmpfs 1536m) ← ephemeral root
        ├── /mnt/ssd (USB SSD, ext4)  ← persistent data
        │       └── ee-kanban/ (docker compose)
        ├── :8088 → Kanban web OR Nginx container
        └── Samba :445 → /srv/ee-workspace
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|------|---------|---------------------|
| **CI** | Continuous Integration | Sandbox validates configs before production |
| **IaC** | Infrastructure as Code | All sandbox configs live in `homelab-iac` repo |
| **SSD** | Solid-State Drive | External USB SSD provides persistent storage |
| **USB** | Universal Serial Bus | SSD connects via USB; quirk fix needed for ASMedia bridge |
| **eMMC** | Embedded MultiMediaCard | Internal 7.4G flash storage on the Pi |
| **RAM** | Random-Access Memory | overlayroot uses RAM for the writable layer |
| **tmpfs** | Temporary File System | In-memory filesystem used as the overlay |
| **fstab** | File System Table | Linux mount config; persisted via overlayroot-chroot |
| **PID** | Process ID | Not directly used, but systemd units track processes |
| **SMB** | Server Message Block | Protocol behind Samba file sharing |
| **ARM64** | 64-bit ARM architecture | Pi 4 is aarch64; container images must match |
| **NUMA** | Non-Uniform Memory Access | Pi 4 reports 2 NUMA nodes (firmware artifact) |
| **ZRAM** | Compressed RAM block device | Swap compression; listed in block devices |
| **NIC** | Network Interface Card | eth0 at 1 Gb/s is the primary network path |
| **SSH** | Secure Shell | Ansible connects to sandbox via SSH |
| **YAML** | Yet Another Markup Language | Config/playbook format used throughout |
| **ext4** | Fourth Extended File System | SSD filesystem format |
| **HTTP** | HyperText Transfer Protocol | Web server and health checks use HTTP |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:46 AM EST.*
