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

## Deployment & Wiring

### How It Fits Together

```
┌─────────────────────────────────────────────┐
│  sandbox (192.168.1.99)                     │
│                                             │
│  ┌───────────────────────────────────────┐  │
│  │  Docker Engine (docker.io)            │  │
│  │  ┌─────────────────────────────────┐  │  │
│  │  │  nginx_sandbox (nginx:alpine)   │  │  │
│  │  │  :80 → host :8088              │  │  │
│  │  └─────────────────────────────────┘  │  │
│  └───────────────────────────────────────┘  │
│                                             │
│  eth0: 1000 Mb/s → LAN                     │
└─────────────────────────────────────────────┘
```

### Service Bring-Up SOP

Per the homelab runbook (`service-bringup-sop.md`), deploying anything new on `sandbox` follows this sequence:

1. **Prepare Directory** — Create the service directory on the node (e.g., `/opt/<service>`)
2. **Deploy via Ansible** — Run the relevant playbook from `~/homelab-iac/playbooks/<service>.yml`
3. **Start & Enable** — Ensure the service is running via systemd or Docker restart policy
4. **Verify** — Health check the endpoint, review logs
5. **Commit & Document** — Push changes to `homelab-iac`, update wiki

### Data Flow

- **Inbound:** HTTP requests to `192.168.1.99:8088` hit the Nginx container on port 80
- **Outbound:** The node can reach other homelab nodes (e.g., `agx-orin`, `maynard-Z170N-Gaming-5`) over the LAN for testing integrations
- **No persistent data** — The Nginx container runs with default config; no volumes are mounted

---

## Profile Registration

From `profile_infra.yaml`, the sandbox node is registered with:

- **Roles (defined & detected):** `staging-worker`, `ci-sandbox`
- **Services defined:** `[]` (empty — Nginx is ad-hoc, not formally tracked)
- **Services detected:** `[]`
- **Drift:** `none`
- **Loaded models:** none

This means the node is intentionally lightweight in its formal profile. The Nginx container is a manual/experimental deployment rather than a managed service with a systemd unit or formal profile entry.

---

## Key Takeaways

- **ARM64 only** — All container images must support `aarch64`
- **No formal service management** — Services are deployed ad-hoc via Ansible playbooks, not tracked in `profile_infra.yaml`
- **Docker-based** — The node relies on Docker for containerized workloads rather than native systemd services
- **Safe experimentation** — Nothing here impacts production; ideal for testing new playbooks, container configs, or network integrations before rolling out to `agx-orin` or `maynard-Z170N-Gaming-5`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:45 PM EST.*
