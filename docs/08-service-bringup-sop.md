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

Run it with `--check --diff` first to preview changes without mutating node state:

```bash
ansible-playbook ~/homelab-iac/playbooks/<service>.yml --check --diff
```

Only after the dry-run output looks correct, execute the real deployment. This two-phase approach (dry-run then apply) is a hard rule — never skip the `--check` pass.

### 4. Start & Enable the Service

Ensure the service is started and enabled using the appropriate init system on the target node:

- **systemd** — for most nodes in the cluster.
- **OpenRC** — for lighter-weight or non-standard distros where applicable.

```bash
systemctl enable --now <service>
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
| **Health Check** | Run a service-specific health check command (e.g., `curl` against a health endpoint, a ping, or a custom probe) to verify the service is functioning. |
| **Logs** | Review service logs for errors or warnings. Address anything unexpected before declaring success. |
| **Rollback** | If issues are found, roll back the service deployment and troubleshoot. Revert any config changes and re-run the Ansible playbook in reverse or from a known-good commit. |

---

## Post-Deployment Hygiene

Once the service is live and verified, close the loop:

1. **Git Commit** — Commit all playbook changes and any new inventory entries to the `homelab-iac` repository. This keeps the IaC source of truth in sync with reality.
2. **Update Wiki** — Link the runbook in `home.md` and update the `services/` section so the service is discoverable.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, ensuring the new service documentation is searchable.

---

## How It All Wires Together

The entire bring-up process is anchored in three layers:

| Layer | Component | Role |
|---|---|---|
| **Source of Truth** | `~/homelab-iac` Git repo | Stores all Ansible playbooks (`playbooks/<service>.yml`), hardware inventory YAMLs (`hardware/<node>.yaml`), and runbooks (`docs/runbooks/`). |
| **Execution** | Ansible + target node | Playbooks are executed from the control node against the target. The `--check --diff` dry-run ensures idempotency before real changes land. |
| **Knowledge & Discovery** | `wiki_manage` + Qdrant RAG | After deployment, the wiki is updated and reindexed so the RAG system can surface runbooks and service docs for future reference. Node discovery (`discover_nodes.py`) auto-syncs new or changed nodes into the hardware inventory. |

Every service follows this same path: **plan → dry-run → deploy → verify → document → reindex**. No shortcuts, no snowflake servers.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:56 PM EST.*
