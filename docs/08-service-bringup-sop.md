# Service Bring-Up Standard Operating Procedure

## Purpose & Scope

This SOP defines the repeatable, zero-surprise process for deploying a new service onto the homelab cluster. It covers every node and service that requires manual setup — from a lightweight DNS sinkhole on `pihole` to a GPU-bound inference workload on `ai-master` or a web application on `sandbox`. The core philosophy is **Infrastructure-as-Code first**: every service is deployed via reproducible, idempotent Ansible playbooks stored in `~/homelab-iac`, never through one-off manual edits.

---

## Pre-Flight Checklist

Before touching a single command, validate four things:

| Check | What to Verify | Why It Matters |
|---|---|---|
| **Node Selection** | Target node has the required hardware profile? | Prevents deploying a CUDA workload to a Pi 4. |
| **Memory / VRAM Budget** | Enough free memory (and VRAM if GPU-bound)? | Avoids OOM kills and resource contention. |
| **Port Availability** | Required ports are free on the target node? | Prevents port collisions that break services. |
| **Secrets Handling** | Credentials, API keys, tokens managed securely? | No plaintext secrets in repos or shell history. |

---

## Node Inventory

Choose a node from the homelab inventory based on the service's hardware requirements. Compute-heavy workloads go to dedicated compute nodes; DNS, proxy, and PXE roles go to infra nodes.

| Node | Typical Role |
|---|---|
| `pihole` | DNS / network infrastructure |
| `maynard-ThinkPad-P53` | General-purpose compute |
| `sandbox` | Testing, experimentation |
| `ai-master` | GPU-bound AI/ML workloads |
| `maynard-Z170N-Gaming-5` | General-purpose compute |
| `agx-orin` | Edge / embedded compute |
| `appliance` | Dedicated appliance role |
| `pi4-worker-01` | Light compute / worker |

---

## Step-by-Step Procedure

### 1. Select Node

Match the service's resource profile to the right node from the inventory above. GPU-dependent workloads (LLM inference, image generation) belong on `ai-master`. Lightweight network services (DNS, DHCP) go on `pihole`. Use `sandbox` for anything experimental before promoting to production nodes.

### 2. Prepare Directory

Create the service directory on the selected node:

```
/opt/<service>
```

This is the canonical location for all service payloads, configs, and data directories. Keeping everything under `/opt` makes cleanup, backup, and auditing straightforward.

### 3. Deploy Service via Ansible

All deployments are driven through Ansible playbooks in the `homelab-iac` repository:

```
~/homelab-iac/playbooks/<service>.yml
```

Run the playbook against the target node. Ansible handles file templating, package installation, user creation, and configuration management idempotently — re-running the playbook on an already-deployed service should produce no changes.

### 4. Start & Enable Service

Ensure the service is started and enabled at boot using the appropriate init system:

- **systemd** — most nodes (Ubuntu, Fedora, etc.)
- **OpenRC** — Alpine-based or minimal containers

```bash
sudo systemctl enable --now <service>
```

### 5. Verify Service

Check the service status and review logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50
```

---

## Verification & Rollback

| Action | Command / Step |
|---|---|
| **Health Check** | Run a service-specific health check command |
| **Logs** | Review service logs for errors or warnings |
| **Rollback** | If issues are found, revert the deployment and troubleshoot |

If a service fails verification, roll back immediately. Remove or disable the service, restore any prior configuration, and diagnose before re-attempting.

---

## Post-Deployment Hygiene

Once the service is confirmed healthy, complete these three steps to keep the homelab self-documenting:

1. **Git Commit** — Commit all playbook and config changes to the `homelab-iac` repository. This ensures the deployment is fully reproducible and auditable.

2. **Update Wiki** — Link the new runbook in `home.md` and update the `services/` section of the wiki so the service appears in the operational inventory.

3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index. This ensures the wiki search and AI assistant can surface the new documentation immediately.

---

## Quick Reference: Full Bring-Up Flow

```
Pre-Flight Check → Select Node → Prepare /opt/<service>
    → Deploy via Ansible → Start & Enable → Verify
    → Git Commit → Update Wiki → Reindex
```

Every service on this cluster follows this same path. No exceptions, no manual-only deployments. If it isn't in `homelab-iac`, it doesn't exist.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:02 PM EST.*
