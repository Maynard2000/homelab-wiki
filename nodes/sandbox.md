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

## Deployed Services

### Nginx Container (`sandbox_nginx.yml`)

A lightweight Nginx instance runs in Docker for testing reverse-proxy configs, static-site serving, or HTTP endpoint validation.

| Component | Detail |
|-----------|--------|
| Container | `nginx_sandbox` |
| Image | `nginx:alpine` |
| Host Port | `8088` → container `80` |
| Restart Policy | `unless-stopped` |
| Docker User | `maynard` (added to `docker` group) |

**Deployment flow:**

1. Ansible installs `docker.io` via apt
2. User `maynard` is added to the `docker` group
3. Docker service is started and enabled
4. Container is pulled and started with port mapping `8088:80`
5. Health check polls `http://192.168.1.99:8088` until HTTP 200 (10 retries, 2s delay)

---

## Reset & Recovery

Recent commits added a **verified `reset_sandbox` tool** that leverages the immutable overlayroot design:

- **Mechanism:** Triggers a reboot, which discards all tmpfs writes and restores the clean base image
- **Verification:** Passes `homelab-iac` inventory and checks boot timestamp to confirm the reset completed
- **Safety gate:** `reset_sandbox` is registered in the mutating-tools confirmation gate, requiring explicit operator approval before execution

This makes sandbox resets a one-command, auditable operation—no manual SSH and reboot required.

---

## Data Flow & Wiring

```
Operator / CI Pipeline
        │
        ▼
  Ansible Playbooks (homelab-iac)
        │
        ├── sandbox-immutable.yml ──► overlayroot config + initramfs rebuild
        │
        └── sandbox_nginx.yml ─────► Docker install → nginx container :8088
                                          │
                                          ▼
                                   HTTP health check (localhost delegate)
```

**Key paths:**

- Playbooks live in `~/homelab-iac/playbooks/`
- Inventory source: `~/homelab-iac/inventory.json`
- No systemd units are formally defined—services run inside Docker or are ephemeral
- The node has no persistent state; all configuration is re-applied via Ansible after each reboot

---

## Operational Notes

- **No drift:** `profile_infra.yaml` confirms defined and detected states match with zero drift
- **No loaded models:** Unlike `agx-orin` or `maynard`, sandbox runs no LLM inference
- **WLAN disabled:** `wlan0` is down; all traffic routes over wired `eth0`
- **Memory:** RAM details not reported in probe data (`max_capacity` empty); the 1536 MB tmpfs overlay cap is the primary memory constraint for writable state

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:45 AM EST.*
