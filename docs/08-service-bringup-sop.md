# Service Bring-Up Standard Operating Procedure

## Purpose & Scope

This SOP defines the repeatable, zero-surprise process for deploying a new service onto the homelab cluster. It covers every node and service that requires manual setup — from a lightweight DNS sinkhole on `pihole` to a GPU-bound inference workload on `ai-master` or a web application on `sandbox`. The core philosophy is **Infrastructure-as-Code first**: every service is deployed via reproducible, idempotent Ansible playbooks stored in `~/homelab-iac`, never through one-off manual edits.

---

## Pre-Flight Checklist

Before touching a single command, validate four things:

| Check | What to Verify | Why It Matters |
|---|---|---|
| **Node Selection** | Does the target node have the required hardware profile (CPU, RAM, GPU)? | Prevents deploying a CUDA workload to a Pi 4 or a memory-hungry service to a constrained appliance. |
| **Memory / VRAM Budget** | Is there enough free memory (and VRAM if GPU-bound) on the chosen node? | Avoids OOM kills and resource contention with existing services. |
| **Port Availability** | Are the required ports free on the target node? | Prevents port collisions that silently break existing services. |
| **Secrets Handling** | Are credentials, API keys, or tokens managed securely? | No plaintext secrets in repos or shell history. |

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
| `pi4-worker-01` | Lightweight worker node |

---

## Step-by-Step Procedure

### 1. Select Node

Based on the service requirements, pick the right node from the inventory above. Match hardware profile to workload demands — GPU inference to `ai-master`, lightweight DNS to `pihole`, experimental deploys to `sandbox`.

### 2. Prepare Directory

Create the service directory on the selected node:

```
/opt/<service>
```

This is the canonical location for all service artifacts on the cluster.

### 3. Deploy Service

Use Ansible playbooks to deploy the service. All playbooks live in the central IaC repository:

```
~/homelab-iac/playbooks/<service>.yml
```

Run the playbook against the target node. Ansible ensures idempotency — re-running the playbook will not duplicate or corrupt state.

### 4. Start Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — for most modern Linux nodes (`systemctl enable --now <service>`)
- **OpenRC** — for lighter or embedded distributions

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50
```

---

## Verification & Rollback

| Action | Command / Step |
|---|---|
| **Health Check** | Run a health check command to verify the service is functioning. |
| **Logs** | Review service logs for errors or warnings. |
| **Rollback** | If issues are found, roll back the deployment and troubleshoot. |

---

## Post-Deployment Hygiene

After a successful deployment, complete three housekeeping tasks:

1. **Git Commit** — Commit all changes to the `homelab-iac` repository so the deployment is reproducible.
2. **Update Wiki** — Link the runbook in `home.md` and update the `services/` section to reflect the new service.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, ensuring the new service documentation is searchable.

---

## Quick Reference Card

| Step | Action |
|---|---|
| 1 | Select node from inventory |
| 2 | Create `/opt/<service>` directory |
| 3 | Deploy via `~/homelab-iac/playbooks/<service>.yml` |
| 4 | Start & enable via systemd or OpenRC |
| 5 | Verify status and logs |
| 6 | Commit, update wiki, reindex |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:50 AM EST.*
