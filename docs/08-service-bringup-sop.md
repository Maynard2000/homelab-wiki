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

Run the playbook with `--check --diff` first to preview changes without mutating remote state. Only after reviewing the diff should you run the playbook for real. This dry-run-first pattern is enforced across the homelab — never modify remote node state without staging and explicit human approval.

### 4. Start & Enable the Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — for most nodes running standard Linux distributions.
- **OpenRC** — for lightweight or Alpine-based nodes.

The service unit file should be managed by the Ansible playbook, not hand-written on the node.

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50
```

---

## Verification & Rollback

| Action | Detail |
|---|---|
| **Health Check** | Run a service-specific health check command (e.g., `curl` against a health endpoint, a ping, or a custom probe script) to verify the service is functioning. |
| **Logs** | Review service logs for errors or warnings. Look for port conflicts, permission issues, or missing dependencies. |
| **Rollback** | If issues are found, roll back the deployment. Revert any configuration changes, stop and disable the service, and troubleshoot before re-attempting. |

---

## Post-Deployment Hygiene

Once the service is live and verified, complete the documentation loop:

1. **Git Commit** — Commit all playbook changes, unit files, and configuration to the `homelab-iac` repository. This keeps the source of truth in sync with what is actually running.
2. **Update Wiki** — Link the new service's runbook in `home.md` and update the `services/` section so the wiki reflects the current state of the cluster.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, ensuring the new documentation is searchable.

---

## How It All Wires Together

The deployment pipeline follows a strict chain:

```
Node Selection → /opt/<service> Directory → Ansible Playbook (~/homelab-iac/playbooks/<service>.yml)
    → Dry Run (--check --diff) → Real Run → systemd/OpenRC Start & Enable
    → Health Check & Log Review → Git Commit → Wiki Update → RAG Reindex
```

Every service on the cluster is traceable back to a playbook in `homelab-iac`. The Ansible playbooks handle directory creation, file templating, unit file installation, and service enablement in a single idempotent run. The `discover_nodes.py` tooling in `lab-runner` can auto-detect new nodes and refresh hardware specs into `homelab-iac/hardware/`, keeping the inventory current. The wiki and RAG index serve as the living documentation layer — updated as the final step so that the knowledge base always reflects deployed reality.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:29 AM EST.*
