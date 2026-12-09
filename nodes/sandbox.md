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

The node uses wired Ethernet exclusively. Wi-Fi is present but disabled.

---

## Storage Layout

- **Primary:** `mmcblk0` — 7.4G eMMC (rotational: no, type: mmc)
- **Swap:** `zram0` — 2G compressed RAM-backed swap

No additional block devices or PCI storage are attached.

---

## Deployment & Wiring

### How It Fits Into the Homelab Pipeline

Per the **Service Bringup SOP** (`runbooks/service-bringup-sop.md`), new services follow a standard flow:

1. **Select target node** — `sandbox` is chosen for pre-production validation
2. **Prepare directory** — create `/opt/<service>` on the node
3. **Deploy via Ansible** — playbooks live in `~/homelab-iac/playbooks/`
4. **Start & enable** — via systemd or Docker restart policies
5. **Verify** — health check + log review
6. **Commit to Git** — update `homelab-iac` repo and wiki

### Service Registry Gap

`sandbox` has **no formally defined services** in `profile_infra.yaml` (`services.defined: []`). The Nginx container deployed by `sandbox_nginx.yml` is not registered in the profile. This means:

- Drift detection won't flag it
- It won't appear in automated service discovery
- It's effectively an **unmanaged workload** until formally registered

### No LLM or Inference Workloads

Unlike `agx-orin` (running `llama-server` on port 8080 with Qwen4-35B) or `maynard-Z170N-Gaming-5` (running `llama-server` on port 8080 with qwen2.5-coder-7b), `sandbox` has no `loaded_models` and no GPU hardware (`gpu_lines: []`). It is purely a container/web staging target.

---

## Key Takeaways

- **Lightweight ARM64 node** — ideal for testing container compatibility before x86 or Jetson deployment
- **Docker-based deployments** — no systemd units; services run as containers with `unless-stopped` restart policy
- **Single exposed port** — `8088/tcp` for Nginx; no other services detected
- **Unmanaged state** — services deployed here aren't tracked in `profile_infra.yaml`, creating a blind spot for drift detection
- **No accelerator** — CPU-only; not suitable for ML inference testing

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:05 PM EST.*
