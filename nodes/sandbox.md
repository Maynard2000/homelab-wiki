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

### How sandbox Fits into the IaC Pipeline

1. **Inventory Registration:** `sandbox` is registered in `profile_infra.yaml` with roles `staging-worker` and `ci-sandbox`. Its endpoint details (IP, SSH port, FQDN) are resolved from `inventory.json`.
2. **Service Definition Gap:** Unlike `agx-orin` and `maynard-Z170N-Gaming-5` (which have `llama-server` formally defined with systemd units and ports), `sandbox` has an empty `services.defined` list. The Nginx container is deployed ad-hoc via the `sandbox_nginx.yml` playbook rather than tracked as a managed service.
3. **Ansible Playbook:** The `sandbox_nginx.yml` playbook targets `hosts: sandbox`, runs with `become: true`, and delegates the health check back to `localhost` to avoid a dependency on the node itself making outbound requests.
4. **Service Bringup SOP:** Per the standard runbook (`service-bringup-sop.md`), any new service on sandbox should follow: prepare directory → deploy via Ansible → start via init system → verify health → commit to `homelab-iac` → update wiki.

### Data Flow

```
Developer workstation
  └─► Ansible (sandbox_nginx.yml)
        └─► sandbox (192.168.1.99)
              ├─► Docker daemon (docker.io)
              │     └─► nginx_sandbox container
              │           └─► :8088 → :80 (nginx:alpine)
              └─► Health check response → localhost
```

---

## Drift & Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | none |

No drift is detected. The node matches its declared intent. Since no services are formally defined in the profile, drift calculations are trivially satisfied.

---

## Key Takeaways

- **Lightweight by design:** 4 ARM cores, 7.4G eMMC—this node is not meant for heavy workloads.
- **ARM64 only:** All container images must support `linux/arm64`.
- **Ad-hoc service model:** Services are deployed via playbooks but not formally tracked in `profile_infra.yaml`. If persistent services are added, they should be registered in the profile's `services.defined` list for proper drift detection.
- **Docker-first:** The node's primary service delivery mechanism is Docker containers managed by Ansible, not systemd units.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:47 AM EST.*
