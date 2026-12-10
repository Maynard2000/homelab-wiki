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
- **Reset:** To update the base OS, run the playbook with `-e overlay_mode=disabled`, reboot, patch the base image, then re-enable the overlay

---

## Deployed Services & Playbooks

### Nginx Container (`sandbox_nginx.yml`)

A lightweight Nginx instance runs in Docker for HTTP testing:

| Setting | Value |
|---------|-------|
| Container | `nginx_sandbox` |
| Image | `nginx:alpine` |
| Host Port | `8088` → Container `80` |
| Restart Policy | `unless-stopped` |

**Deployment flow:**

1. Ensures `docker.io` is installed via apt
2. Adds user `maynard` to the `docker` group
3. Starts and enables the `docker` systemd service
4. Pulls and runs the `nginx:alpine` container on port 8088
5. Verifies HTTP 200 response from `http://192.168.1.99:8088` (10 retries, 2s delay)

---

## Reset Tooling

Recent commits added a **verified `reset_sandbox` tool** that leverages the immutable overlayroot design:

- **Purpose:** Triggers a reboot to wipe all root filesystem changes, returning the node to its clean base image
- **Confirmation gate:** Added to `mutating_tools` confirmation gate (commit `e79e263`)—requires explicit operator approval before execution
- **Verification:** Passes `homelab-iac` `inventory.ini` and verifies boot timestamp change post-reset (commit `3aa41d3`)

This tool is safe to use because the overlayroot guarantees no persistent state survives a reboot.

---

## Data Flow & Wiring

```
Operator → Ansible Playbook → sandbox (192.168.1.99)
                                    │
                                    ├── overlayroot (tmpfs 1536m)
                                    │     └── All writes → RAM (wiped on reboot)
                                    │
                                    ├── Docker Engine
                                    │     └── nginx_sandbox :8088→80
                                    │
                                    └── eMMC (mmcblk0, 7.4G)
                                          └── Read-only base image
```

**Key ports:**

- `8088/tcp` — Nginx container (HTTP)
- `22/tcp` — SSH (Ansible management)

---

## Operational Notes

- **No persistent services:** Since the root is immutable, any service deployed here is ephemeral. Use this node for validation only—never for production workloads.
- **ARM64 only:** All container images must support `linux/arm64`. The Pi 4's Cortex-A72 will not run x86_64 images.
- **Memory:** The tmpfs overlay is capped at 1536 MB. Heavy workloads may exhaust available RAM.
- **Network:** `wlan0` is down; all traffic flows over `eth0` (Gigabit Ethernet).
- **No drift:** `profile_infra.yaml` confirms defined state matches detected state with zero drift.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:51 PM EST.*
