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

### Python3 HTTP (System)

A `python3` HTTP service occupies **port 8080** on this node. This is a system-level process, not containerized.

---

## Port Map

| Port | Service | Notes |
|------|---------|-------|
| 8080 | Python3 HTTP | System process; do not reuse |
| 8088 | Nginx (Docker) | `nginx_sandbox` container |

⚠️ **Port 8080 is occupied.** Do not bind containers to this port.

---

## Deployment & Wiring

### Ansible Playbook: `sandbox_nginx.yml`

```
hosts: sandbox
become: true
```

The playbook targets the `sandbox` host group and runs with elevated privileges. It uses `community.docker.docker_container` for container lifecycle management and `ansible.builtin.uri` for post-deploy verification (delegated to localhost to avoid loopback issues).

### Service Bringup SOP

Per the homelab runbook (`service-bringup-sop.md`), deploying a new service to `sandbox` follows:

1. **Select node** — `sandbox` chosen for non-critical workloads
2. **Prepare directory** — Create `/opt/<service>` on the node
3. **Deploy** — Run the relevant Ansible playbook from `~/homelab-iac/playbooks/`
4. **Start & enable** — Use systemd or Docker restart policies
5. **Verify** — Health check + log review
6. **Commit** — Push changes to `homelab-iac` repo

### Data Flow

```
[Ansible Control Node]
  → SSH → sandbox (192.168.1.99)
    → Docker daemon
      → nginx_sandbox container (:80)
        → Exposed on host :8088
```

---

## Lessons Learned

- **Port conflicts are real:** Port 8080 was already claimed by a system Python process. Always run `ss -tlnp` before assigning ports.
- **ARM64 compatibility:** Not all Docker images ship multi-arch manifests. Verify with `docker manifest inspect <image>` before deploying.
- **No formal service registry:** Since `sandbox` has no defined services in `profile_infra.yaml`, services deployed here are tracked only via playbooks and ad-hoc documentation. Consider formalizing if services become persistent.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:35 AM EST.*
