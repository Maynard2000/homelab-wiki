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
- **Reset:** Rebooting the node returns it to a clean base image state
- **Maintenance:** To patch the base OS, run the playbook with `-e overlay_mode=disabled`, reboot, apply updates, then re-enable the overlay

---

## Deployed Playbooks

### sandbox-immutable.yml

Configures the tmpfs overlay described above. Three tasks run in sequence:

1. Install the `overlayroot` package via `apt`
2. Write `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`
3. Rebuild initramfs (only if config changed and not in check mode)

### sandbox_nginx.yml

Deploys a containerized Nginx instance for HTTP testing:

| Setting | Value |
|---------|-------|
| Container | `nginx_sandbox` |
| Image | `nginx:alpine` |
| Host port | `8088` → container port `80` |
| Restart policy | `unless-stopped` |

**Task flow:**

1. Ensure `docker.io` is installed
2. Add user `maynard` to the `docker` group
3. Start and enable the Docker service
4. Pull and run the Nginx container on port 8088
5. Poll `http://192.168.1.99:8088` until HTTP 200 (10 retries, 2s delay)
6. Report verification status

---

## Data Flow & Wiring

The sandbox has **no persistent services** registered in `profile_infra.yaml`. It does not run `llama-server`, `qdrant`, or `raphael-rag`. Instead, it functions as a transient test bed:

- **Ansible → sandbox:** Playbooks are pushed from the `homelab-iac` repo over SSH
- **Docker containers:** Ephemeral workloads run on ports like 8088, wiped on reboot
- **No inbound dependencies:** Other nodes do not call sandbox for inference or data

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **CI** | Continuous Integration | Sandbox validates playbooks before production promotion |
| **eMMC** | embedded MultiMediaCard | The 7.4G flash storage on the Pi 4; overlayroot protects it from wear |
| **IaC** | Infrastructure as Code | All sandbox config lives in version-controlled Ansible playbooks |
| **NUMA** | Non-Uniform Memory Access | Pi 4 reports two NUMA nodes; relevant for CPU affinity tuning |
| **RAM** | Random-Access Memory | The tmpfs overlay writes to RAM, making the root filesystem volatile |
| **SSH** | Secure Shell | The transport used by Ansible to reach sandbox at 192.168.1.99 |
| **tmpfs** | Temporary File System | A RAM-backed filesystem; overlayroot uses it to capture all writes |
| **YAML** | Yet Another Markup Language | Format of all IaC files (`profile_infra.yaml`, `sandbox.yaml`) |
| **zram** | Compressed RAM block device | Provides swap in RAM; listed in block devices alongside eMMC |
| **Initramfs** | Initial RAM Filesystem | Rebuilt so the overlayroot hook loads early in the boot process |
| **Drift** | Configuration Drift | Sandbox shows zero drift—defined state matches detected state |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:29 AM EST.*
