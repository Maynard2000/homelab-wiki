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

| Device | Type | Size |
|--------|------|------|
| `mmcblk0` | eMMC | 7.4G |
| `zram0` | compressed RAM swap | 2G |

No PCI devices are present. Storage is limited—container images should be kept minimal.

---

## Deployment & Wiring

### How It Connects to the Homelab

- **Inventory:** `sandbox` is registered in `profile_infra.yaml` with roles `staging-worker` and `ci-sandbox`.
- **Ansible Target:** Playbooks reference `hosts: sandbox` and use `become: true` for root-level operations.
- **SSH Access:** User `maynard` connects via SSH; the `docker` group membership allows container management without `sudo` after initial setup.

### Service Lifecycle

Since no systemd units are formally defined for `sandbox` in `profile_infra.yaml`, services here run as Docker containers managed by the Docker daemon (which *is* a systemd service). The container's `unless-stopped` restart policy ensures resilience across reboots.

### Data Flow

```
[Ansible Control Node]
        │
        ▼  (SSH, port 22)
[sandbox 192.168.1.99]
        │
        ├── Docker daemon (systemd)
        │       └── nginx_sandbox container
        │               └── :8088 → :80 (Nginx)
        │
        └── eMMC storage (mmcblk0, 7.4G)
```

### Verification SOP

Per the homelab service bring-up runbook:

1. Deploy via `~/homelab-iac/playbooks/sandbox_nginx.yml`
2. Health check: `curl http://192.168.1.99:8088` must return HTTP 200
3. Review container logs: `docker logs nginx_sandbox`
4. Commit any IaC changes to `homelab-iac` repo

---

## Drift & Future State

| Category | Status |
|----------|--------|
| Defined roles | `staging-worker`, `ci-sandbox` |
| Detected roles | `staging-worker`, `ci-sandbox` |
| Future roles | *(none planned)* |
| Drift | None |

No models are loaded on this node. It remains a lightweight experimentation target—ideal for validating ARM64 container compatibility before promoting workloads to `agx-orin` or `maynard-Z170N-Gaming-5`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:53 AM EST.*
