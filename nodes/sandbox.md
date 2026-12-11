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
- **Reset:** Simply reboot to wipe all changes and return to the clean base image
- **Update base OS:** Run with `-e overlay_mode=disabled`, reboot, patch, then re-enable

---

## Deployed Services & Playbooks

### Nginx Container (`sandbox_nginx.yml`)

A lightweight Nginx instance runs in Docker for HTTP testing:

- **Image:** `nginx:alpine` (ARM64-compatible)
- **Host port:** `8088` → container port `80`
- **Container name:** `nginx_sandbox`
- **Restart policy:** `unless-stopped`
- **Verification:** Playbook polls `http://192.168.1.99:8088` until HTTP 200

### Docker Prerequisites

The playbook ensures Docker is installed (`docker.io`), adds user `maynard` to the `docker` group, and enables the Docker systemd service.

---

## Ansible Inventory & Connection

Per lessons learned, the inventory at `~/homelab-iac/inventories/sandbox/hosts.yml` must use:

- `ansible_connection: ssh` (never `local`)
- Correct host targeting for `192.168.1.99`

---

## Data Flow & Integration

The sandbox is **not** a permanent service node. It does not run Qdrant, llama-server, or RAG services. Instead, it feeds into the homelab pipeline by:

1. Prototyping container configs and Ansible playbooks
2. Validating ARM64 compatibility before promotion to `agx-orin`
3. Testing immutable-root behavior for edge deployments

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **CI** | Continuous Integration | Sandbox validates configs before CI/CD promotion |
| **IaC** | Infrastructure as Code | All sandbox configs live in `homelab-iac` repo |
| **RAM** | Random Access Memory | tmpfs overlay uses RAM for writable layer |
| **SSH** | Secure Shell | Required connection method for Ansible targeting |
| **HTTP** | HyperText Transfer Protocol | Nginx container serves HTTP on port 8088 |
| **eMMC** | embedded MultiMediaCard | The Pi's onboard 7.4G flash storage |
| **NUMA** | Non-Uniform Memory Access | Listed in CPU topology (Pi has 2 NUMA nodes) |
| **tmpfs** | Temporary File System | In-memory filesystem used by overlayroot |
| **ARM64** | 64-bit ARM architecture | Sandbox is aarch64; images must match |
| **SOP** | Standard Operating Procedure | Service bringup runbook applies to sandbox tests |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:59 AM EST.*
