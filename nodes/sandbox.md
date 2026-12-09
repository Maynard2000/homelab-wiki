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

## Network Interfaces

| Interface | State | Speed | Driver |
|-----------|-------|-------|--------|
| `eth0` | up | 1000 Mb/s | `bcmgenet` |
| `wlan0` | down | n/a | `brcmfmac` |

All homelab traffic routes over wired `eth0`. Wi-Fi is present but unused.

---

## Storage Layout

- **Primary:** `mmcblk0` — 7.4G eMMC (rotational: no, type: mmc)
- **Swap:** `zram0` — 2G compressed RAM-backed swap

No additional block devices or PCI storage are attached.

---

## Deployment & Wiring

### How sandbox Fits into the IaC Pipeline

1. **Inventory Registration:** `sandbox` is registered in `profile_infra.yaml` with roles `staging-worker` and `ci-sandbox`. Its endpoint details resolve from `inventory.json` via variable interpolation.
2. **Service Definition:** The `services.defined` list is intentionally empty—no persistent services are declared at the profile level. This keeps the node clean for ad-hoc experiments.
3. **Playbook Execution:** Services are deployed via targeted Ansible playbooks (e.g., `sandbox_nginx.yml`) rather than a global site-wide playbook. This follows the homelab's service bring-up SOP: prepare directory → deploy via playbook → start → verify → commit to `homelab-iac`.
4. **Drift Detection:** The discovery process probes hardware specs and records them in `sandbox.yaml`. Since no services are formally defined, drift is reported as `none`.

### Data Flow

```
Operator workstation
  └─► Ansible (sandbox_nginx.yml)
        └─► sandbox (192.168.1.99)
              ├─► docker.io (package)
              ├─► nginx_sandbox container (:8088→:80)
              └─► Health check (localhost polls :8088)
```

---

## Key Differences from Production Nodes

| Aspect | sandbox | agx-orin / maynard |
|--------|---------|---------------------|
| Arch | aarch64 (Pi 4) | aarch64 (Orin) / x86_64 |
| Services defined | None | llama-server |
| GPU | None | nvgpu / GTX 1080 Ti |
| Role | Staging/CI | Inference/Strategy |

---

## Operational Notes

- **No systemd units** are managed on this node beyond Docker itself.
- **No LLM models** are loaded—`loaded_models` is empty.
- **Future roles** list is empty; no planned expansions are tracked.
- Use this node to validate ARM64 container compatibility before promoting workloads to `agx-orin`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:59 PM EST.*
