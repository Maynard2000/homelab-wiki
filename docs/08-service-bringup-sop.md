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

**Key principles:**

- **Idempotent playbooks** — every playbook must be safe to re-run without side effects.
- **Dry-run first** — always verify with `--check --diff` before executing for real. This catches unintended changes before they touch live node state.
- **No manual edits** — prefer reproducible Ansible over one-off shell commands. If source code or web UI edits are needed (Python, HTML, CSS, JS, or Ansible source in `lab-runner` or `homelab-iac`), those go through a staged diff workflow with human approval.

### 4. Start Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — for most nodes running standard Linux distributions.
- **OpenRC** — for Alpine-based or lightweight distributions.

```bash
# systemd example
sudo systemctl enable --now <service>

# OpenRC example
sudo rc-service <service> start
sudo rc-update add <service> default
```

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

```bash
# Check service status
systemctl status <service>

# Review recent logs
journalctl -u <service> --no-pager -n 50
```

---

## Verification & Rollback

| Step | Action |
|---|---|
| **Health Check** | Run a service-specific health check command (e.g., `curl localhost:<port>/health`) to verify the service is responding. |
| **Logs** | Review service logs for any errors, warnings, or unexpected behavior. |
| **Rollback** | If issues are found, roll back the deployment. This means reverting the Ansible playbook changes, re-running the playbook to restore prior state, and troubleshooting from there. |

---

## Post-Deployment Hygiene

Once the service is live and verified, complete the documentation loop:

| Task | Detail |
|---|---|
| **Git Commit** | Commit all playbook and configuration changes to the `homelab-iac` repository. |
| **Update Wiki** | Link the runbook in `home.md` and update the `services/` section with the new service entry. |
| **Reindex** | Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index so the new service is discoverable via search. |

---

## How It All Wires Together

The deployment pipeline follows a strict flow:

```
Pre-Flight Checks
       │
       ▼
  Node Selection ──► /opt/<service> directory created
       │
       ▼
  Ansible Playbook (~/homelab-iac/playbooks/<service>.yml)
       │  dry-run: --check --diff
       │  live run: idempotent execution
       ▼
  Init System (systemd / OpenRC)
       │  enable + start
       ▼
  Verification (health check + logs)
       │
       ├── Pass ──► Git commit ──► Wiki update ──► RAG reindex
       │
       └── Fail ──► Rollback ──► Troubleshoot
```

**Safe by default**: the homelab enforces a read-only-first policy. Diagnostics run before any state changes. Remote node state is never modified without staging and explicit human approval. Every Ansible playbook is verified with `--check --diff` before live execution, ensuring no surprise mutations reach production nodes.

This SOP, combined with the Ansible-driven deployment model and the post-deployment documentation loop, ensures every service lands correctly, is tracked in Git, and remains discoverable across the homelab's knowledge base.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:31 UTC.*
