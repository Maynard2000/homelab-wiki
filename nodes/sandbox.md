# Node Deep-Dive: sandbox

## Overview

`sandbox` is a dedicated staging and CI experimentation node in the homelab. It serves as a safe playground for prototyping containers, testing Ansible playbooks, and validating configurations before promoting them to production nodes like `agx-orin` or `maynard-Z170N-Gaming-5`.

---

## Hardware & Identity

| Property | Value |
|----------|-------|
| Node | `sandbox` (`192.168.1.99`) |
| Model | Raspberry Pi 4 Model B Rev 1.5 |
| Architecture | aarch64 (ARM64) |
| CPU | Cortex-A72, 4 cores @ 1800 MHz |
| Network | eth0 @ 1000 Mb/s (`bcmgenet`) |
| Storage | 7.4G eMMC (`mmcblk0`) + 2G zram |
| Probed | 2026-12-06T08:53:32Z |

**Key Constraint:** Always verify container images support `linux/arm64` before deploying here.

---

## Role in the Homelab

| Role | Purpose |
|------|---------|
| `staging-worker` | Pre-production testing ground |
| `ci-sandbox` | CI/CD pipeline validation |

**Status:** Active, no drift detected. No services formally defined in `profile_infra.yaml`—this node operates as an ad-hoc experimentation target.

---

## Installed Services

### Nginx Container (Ansible-Deployed)

The `sandbox_nginx.yml` playbook deploys a lightweight Nginx instance via Docker:

- **Container Name:** `nginx_sandbox`
- **Image:** `nginx:alpine`
- **Port Mapping:** Host `8088` → Container `80`
- **Restart Policy:** `unless-stopped`
- **User:** `maynard` (added to `docker` group)

**Playbook Flow:**

1. Ensures `docker.io` is installed and the Docker service is started/enabled
2. Adds user `maynard` to the `docker` group
3. Pulls and starts the `nginx:alpine` container with port mapping
4. Runs a health check polling `http://192.168.1.99:8088` until HTTP 200 (10 retries, 2s delay)
5. Reports verification status

---

## Immutable Root Filesystem (overlayroot)

The `sandbox-immutable.yml` playbook configures a **tmpfs-based overlayroot** so that every reboot resets the root filesystem back to a clean base image. This makes `sandbox` ideal for disposable experiments—any accidental breakage is wiped on restart.

**Configuration:**

- **Overlay mode:** `tmpfs:size=1536m` (1.5 GB RAM-backed overlay)
- **Config file:** `/etc/overlayroot.conf`
- **Initramfs hook:** Rebuilt via `update-initramfs -u` when config changes

**How to update the base OS:**

1. Run the playbook with `-e overlay_mode=disabled`
2. Reboot (now writable)
3. Apply patches/updates
4. Re-enable overlayroot and reboot again

---

## Network Interfaces

| Interface | State | Speed | Driver |
|-----------|-------|-------|--------|
| `eth0` | up | 1000 Mb/s | `bcmgenet` |
| `wlan0` | down | n/a | `brcmfmac` |

Only wired Ethernet is active. Wi-Fi is available but unused.

---

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Purpose |
|----------|---------|
| `sandbox_nginx.yml` | Deploy Nginx container |
| `sandbox-immutable.yml` | Configure tmpfs overlayroot |

Both playbooks target `hosts: sandbox` with `become: true` (root privileges).

### Data Flow

```
Operator → Ansible → sandbox (192.168.1.99)
                         ↓
                    Docker daemon
                         ↓
                    nginx_sandbox:8088
```

No systemd services are formally registered in `profile_infra.yaml` for this node. The Nginx container runs under Docker's restart policy (`unless-stopped`), not a systemd unit.

### Recent Git Activity

Recent commits show `sandbox` is referenced in:
- Telemetry metadata (renamed from `pi4-worker-01` to `worker-01`)
- Task heartbeats and ticket engine wiring
- Tool routing (`create_tool` routes to `agx-orin`, not sandbox)

---

## Key Takeaways

1. **Disposable by design** — overlayroot ensures no persistent state survives reboot
2. **ARM64 constraint** — all containers must support `linux/arm64`
3. **No formal services** — operates as ad-hoc experimentation target
4. **Docker-first** — containerized workloads, not systemd services
5. **Safe staging ground** — test playbooks here before promoting to production nodes

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:57 AM EST.*
