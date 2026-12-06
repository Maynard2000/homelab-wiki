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

Run the playbook with `--check --diff` first to preview changes before applying. This dry-run pattern is mandatory — it catches port conflicts, missing dependencies, and idempotency violations before any state is mutated on the target node.

### 4. Start Service

Ensure the service is started and enabled using the appropriate init system. The homelab uses **systemd** on most nodes (Ubuntu/Debian-based machines like `maynard-ThinkPad-P53`, `sandbox`, `ai-master`, `maynard-Z170N-Gaming-5`). Some lightweight nodes (e.g., Alpine-based appliances) may use **OpenRC** instead.

```bash
sudo systemctl enable --now <service>
```

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50 --no-pager
```

---

## Verification & Rollback

| Phase | Action |
|---|---|
| **Health Check** | Run a service-specific health check command (e.g., `curl` against a health endpoint, `ping`, or a custom probe script) to verify the service is functioning. |
| **Logs** | Review service logs via `journalctl` or application-level log files for any errors or warnings. |
| **Rollback** | If issues are found, revert the deployment. This means disabling and stopping the service, removing the `/opt/<service>` directory, and reverting any Ansible-applied changes. Troubleshoot from logs before re-attempting. |

---

## Post-Deployment Hygiene

Once the service is live and verified, complete three housekeeping tasks:

1. **Git Commit** — Commit all playbook changes, inventory updates, and configuration files to the `homelab-iac` repository. This ensures the deployment is reproducible and auditable.

2. **Update Wiki** — Link the new service's runbook in `home.md` and update the `services/` section to reflect the addition.

3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index so the new service documentation is searchable.

---

## How It All Wires Together

The deployment pipeline follows a strict data flow:

```
Node Selection → Directory Prep → Ansible Playbook (~/homelab-iac/playbooks/<service>.yml)
    → Dry Run (--check --diff) → Apply → systemd/OpenRC Start → Verify → Git Commit → Wiki Update → RAG Reindex
```

Every service on the cluster is anchored to `/opt/<service>` on its target node, managed by a systemd unit (or OpenRC equivalent), and codified in an Ansible playbook within `~/homelab-iac`. The `homelab-iac` repository is the single source of truth — no service exists on any node unless its deployment is reproducible from that repo. The wiki and RAG index serve as the operational knowledge layer, keeping documentation in sync with live infrastructure state.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:45 UTC.*
