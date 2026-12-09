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

---

## Block Devices

| Device | Size | Type |
|--------|------|------|
| `mmcblk0` | 7.4G | eMMC |
| `zram0` | 2G | Compressed RAM |

---

## Deployment & Wiring

### How It Connects

- **SSH Access:** Standard SSH on the inventory-defined port (referenced via `${INVENTORY.sandbox.ssh_port}`)
- **Ansible Target:** The `sandbox` host group in `inventory.json` maps to `192.168.1.99`
- **No systemd services:** This node runs no formally managed systemd units; services are containerized or ad-hoc

### Data Flow

```
Developer Workstation
        │
        ▼ (SSH / Ansible)
   sandbox (192.168.1.99)
        │
        ├── Docker Engine
        │     └── nginx_sandbox (:8088 → :80)
        │
        └── Experimentation / CI runs
```

### Service Bringup SOP (from runbooks)

When deploying new services to `sandbox`, follow the standard procedure:

1. **Select Node:** Confirm `sandbox` is the target (not `agx-orin`, `appliance`, or `pi4-worker-01`)
2. **Prepare Directory:** Create the service directory (e.g., `/opt/<service>`)
3. **Deploy via Ansible:** Use playbooks from `~/homelab-iac/playbooks/<service>.yml`
4. **Start & Enable:** Use systemd or Docker restart policies as appropriate
5. **Verify:** Run health checks and review logs
6. **Commit:** Push changes to `homelab-iac` and update wiki

---

## Profile State Summary

| Field | Value |
|-------|-------|
| Registered | ✅ true |
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |
| Services defined | 0 |
| Services detected | 0 |
| Loaded models | none |

---

## Key Takeaways

- **Lightweight by design:** With only 4 ARM cores and 7.4G eMMC, `sandbox` is not a compute node—it's a validation gate.
- **No persistent service registry:** Unlike `agx-orin` or `maynard-Z170N-Gaming-5` which run `llama-server` on port 8080, `sandbox` has no formally tracked services in `profile_infra.yaml`.
- **Docker-first:** Containerization is the preferred deployment method here, keeping the host clean and experiments disposable.
- **ARM64 discipline:** Every image pulled must have an `arm64` variant—x86-only images will fail silently or refuse to start.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:40 AM EST.*
