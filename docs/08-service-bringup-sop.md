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

Run it with `--check --diff` first to preview changes without mutating the target node. This dry-run step is mandatory — it catches port conflicts, missing dependencies, and idempotency violations before they become outages.

### 4. Start & Enable the Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — for most nodes running standard Linux distributions.
- **OpenRC** — for lighter or non-systemd environments.

The service unit file should be managed by the Ansible playbook, not hand-written on the node.

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50
```

---

## Verification & Rollback

| Phase | Action |
|---|---|
| **Health Check** | Run a service-specific health check command (e.g., `curl` against a health endpoint, `ping`, or a custom probe script) to verify the service is functioning. |
| **Logs** | Review service logs for errors, warnings, or unexpected restarts. |
| **Rollback** | If issues are found, revert the deployment. Because all changes are Ansible-managed, rollback means reverting the playbook changes and re-running the playbook to restore the previous state. |

---

## Post-Deployment Hygiene

After a successful deployment, three things must happen to keep the homelab's documentation and automation in sync:

| Step | Detail |
|---|---|
| **Git Commit** | Commit all playbook and configuration changes to the `homelab-iac` repository. This ensures the deployment is reproducible and auditable. |
| **Update Wiki** | Link the new runbook in `home.md` and update the `services/` section of the wiki so the service appears in the knowledge base. |
| **Reindex** | Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, making the new service documentation searchable. |

---

## How It All Wires Together

The entire bring-up process is anchored by three components working in concert:

1. **`homelab-iac` repository** — The single source of truth. All Ansible playbooks (`playbooks/<service>.yml`), hardware inventory YAML files (`hardware/<node>.yaml`), and runbooks (`docs/runbooks/`) live here. Every service deployment starts and ends here.

2. **Node discovery & hardware inventory** — The `discover_nodes.py` tool scans the cluster, syncs detected infrastructure, and ensures each node has a corresponding hardware spec file in `homelab-iac/hardware/`. This keeps the node inventory table above accurate and prevents deploying to a node whose specs are unknown.

3. **Wiki & RAG integration** — Runbooks follow a standard structure (Purpose & Scope → Pre-Flight Checklist → Step-by-Step Procedure → Verification & Rollback → Post-Deployment Hygiene) under `runbooks/<kebab-case-name>.md`. Once published, they are indexed into Qdrant via `wiki_manage`, making them retrievable for future troubleshooting and automation.

The data flow is straightforward: **discover nodes → select target → write Ansible playbook → dry-run with `--check --diff` → deploy → verify → commit to Git → update wiki → reindex**. Every step is idempotent and reversible, which is the entire point.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:16 AM EST.*
