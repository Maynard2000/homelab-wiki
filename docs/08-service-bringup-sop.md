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

Run the playbook with `--check --diff` first to preview changes without mutating the target node. This dry-run step is mandatory — it catches port conflicts, missing dependencies, and idempotency violations before they become incidents.

### 4. Start Service

Ensure the service is started and enabled using the appropriate init system. The homelab uses **systemd** on most nodes (and **OpenRC** where applicable). The standard pattern is:

```bash
sudo systemctl enable --now <service>
```

This both starts the service immediately and ensures it survives reboots.

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50 --no-pager
```

Look for clean startup, no error-level log lines, and expected port bindings.

---

## Verification & Rollback

| Action | Command / Method |
|---|---|
| **Health Check** | Run a service-specific health check command (e.g., `curl` against a health endpoint, `ping`, or a custom probe script) to verify the service is functioning. |
| **Logs** | Review service logs via `journalctl` for any errors or warnings that indicate misconfiguration. |
| **Rollback** | If issues are found, roll back the service deployment and troubleshoot. This means reverting any Ansible-applied changes and stopping/disabling the service unit. |

---

## Post-Deployment Hygiene

Once the service is verified and stable, complete the documentation loop:

| Step | Action |
|---|---|
| **Git Commit** | Commit all playbook changes and configuration to the `homelab-iac` repository. |
| **Update Wiki** | Link the runbook in `home.md` and update the `services/` section to reflect the new deployment. |
| **Reindex** | Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index so the new service documentation is searchable. |

---

## How It All Wires Together

The deployment pipeline follows a strict flow:

```
Node Selection → /opt/<service> Directory → Ansible Playbook (~/homelab-iac/playbooks/<service>.yml)
    → Dry Run (--check --diff) → systemd Enable & Start → Health Check & Log Review
    → Git Commit → Wiki Update → RAG Reindex
```

Every service on the cluster is traceable through this chain. The Ansible playbooks in `~/homelab-iac` are the single source of truth for what is installed and how it is configured. The `discover_nodes.py` tooling can refresh hardware inventory YAML files under `~/homelab-iac/hardware/` to ensure node specs stay current. The wiki, `home.md`, and the Qdrant RAG index form the documentation layer that keeps the knowledge base in sync with live infrastructure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:51 AM EST.*
