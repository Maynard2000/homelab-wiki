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

Run it in check-and-diff mode first to preview changes without mutating the target node:

```bash
ansible-playbook ~/homelab-iac/playbooks/<service>.yml --check --diff
```

Once the dry run looks correct, execute the playbook for real. This two-phase approach — dry run then live run — is the standard pattern enforced across the homelab.

### 4. Start & Enable the Service

Ensure the service is started and enabled using the appropriate init system. Most nodes in the cluster use **systemd**; some edge or lightweight nodes may use **OpenRC**.

```bash
systemctl enable --now <service>
```

This both starts the service immediately and ensures it survives a reboot.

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
| **Health Check** | Run a service-specific health check command (e.g., `curl` against a health endpoint, a process check, or a custom probe script) to verify the service is functioning. |
| **Logs** | Review service logs for errors or warnings. Look for bind failures, permission issues, or missing dependencies. |
| **Rollback** | If issues are found, roll back the deployment. This means reverting the Ansible changes, stopping and disabling the service, and troubleshooting before re-attempting. |

---

## Post-Deployment Hygiene

After the service is live and verified, complete the documentation loop:

| Step | Detail |
|---|---|
| **Git Commit** | Commit all playbook changes and configuration to the `homelab-iac` repository. The repo is the single source of truth for cluster state. |
| **Update Wiki** | Link the runbook in `home.md` and update the `services/` section to reflect the new deployment. |
| **Reindex** | Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index so the new service documentation is searchable. |

---

## How It All Wires Together

The deployment pipeline follows a strict flow:

```
Node Selection → /opt/<service> Directory → Ansible Playbook (~/homelab-iac/playbooks/<service>.yml)
    → Dry Run (--check --diff) → Live Deploy → systemctl enable --now
    → Health Check + Log Review → Git Commit → Wiki Update → RAG Reindex
```

**Key architectural points:**

- **`~/homelab-iac`** is the Infrastructure-as-Code repository. All playbooks, inventory files, and hardware specs live here. The `hardware/` directory stores per-node YAML specs (auto-refreshed by `discover_nodes.py`), and `playbooks/` holds the Ansible playbooks for each service.
- **Ansible** is the deployment engine. Playbooks are idempotent — running them multiple times produces the same result. The `--check --diff` flag provides a safe preview before any mutation.
- **systemd** (or OpenRC on edge nodes) manages service lifecycle. Every service must be both `enabled` (starts on boot) and `started` (running now).
- **Qdrant RAG** indexes the wiki. After any documentation change, `wiki_manage` with `action="reindex"` ensures the knowledge base stays current and searchable.
- **Node discovery** is automated. The `discover_nodes.py` tool scans the network, syncs detected infrastructure, and refreshes hardware specs for any new or unknown nodes — keeping the inventory table above accurate without manual intervention.

This SOP ensures every service deployment is **reproducible, documented, and reversible** — the three pillars of a well-run homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:09 AM EST.*
