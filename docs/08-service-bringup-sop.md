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
| `maynard-Z170N-Gaming-5` | Compute / proxy services |
| `agx-orin` | Edge compute, code drafting |
| `appliance` | Dedicated utility services |
| `pi4-worker-01` | Lightweight worker tasks |

---

## Step-by-Step Procedure

### 1. Select Node

Match the service's hardware profile against the inventory table above. Dedicated compute nodes handle heavy workloads; infra nodes handle DNS, proxy, and PXE duties.

### 2. Prepare Directory

Create the canonical service directory on the selected node:

```
/opt/<service>
```

This is the standard location for all service installations across the cluster.

### 3. Deploy Service via Ansible

Use the homelab's Infrastructure-as-Code repository to deploy. The playbook lives at:

```
~/homelab-iac/playbooks/<service>.yml
```

Run the playbook with `--check --diff` first to preview changes without mutating node state. This dry-run step is mandatory — it catches port conflicts, missing dependencies, and idempotency violations before they hit production.

### 4. Start Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — for most nodes (standard Linux distributions across the cluster).
- **OpenRC** — for lightweight or Alpine-based nodes where applicable.

The service unit must be both `started` and `enabled` so it survives reboots.

### 5. Verify Service

Check the service status and logs to ensure it is running correctly:

- Confirm the process is active (`systemctl status <service>` or equivalent).
- Review logs for errors, warnings, or unexpected output.
- Run a health-check command specific to the service to confirm end-to-end functionality.

---

## Verification & Rollback

| Phase | Action |
|---|---|
| **Health Check** | Run a service-specific health check command to verify the service is functioning as expected. |
| **Logs** | Review service logs for any errors or warnings that indicate misconfiguration or resource issues. |
| **Rollback** | If issues are found, roll back the service deployment and troubleshoot before retrying. |

---

## Post-Deployment Hygiene

After a successful deployment, three tasks close the loop:

1. **Git Commit** — Commit all playbook changes and configuration to the `homelab-iac` repository. This ensures the deployment is reproducible and auditable.
2. **Update Wiki** — Link the new runbook in `home.md` and update the `services/` section to reflect the newly deployed service.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index so the new service documentation is searchable.

---

## How It All Wires Together

The deployment pipeline follows a strict flow:

```
Pre-Flight Checks → Node Selection → /opt/<service> Directory →
Ansible Playbook (~/homelab-iac/playbooks/<service>.yml) →
Dry Run (--check --diff) → Start & Enable (systemd/OpenRC) →
Verify (status + logs + health check) → Git Commit → Wiki Update → RAG Reindex
```

Every service on the cluster is governed by this same pattern. The Ansible playbooks in `~/homelab-iac` are the single source of truth — no service should exist on a node that isn't codified there. The hardware inventory is kept in sync via `discover_nodes.py`, which auto-detects new nodes and refreshes hardware specs into `~/homelab-iac/hardware/`. This ensures the node inventory table above stays current without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:46 UTC.*
