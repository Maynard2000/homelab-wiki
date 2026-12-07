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

Run it with `--check --diff` first to preview changes without mutating the target node. Only after the dry-run output looks correct, execute the playbook for real. This two-phase approach — dry-run then apply — is mandatory across the cluster.

### 4. Start Service

Ensure the service is started and enabled using the appropriate init system. Most nodes use **systemd**; some lightweight or embedded nodes may use **OpenRC**. The service unit should be enabled so it survives reboots:

```bash
systemctl enable --now <service>
```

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
| **Health Check** | Run a health check command (HTTP probe, process check, or port listener) to verify the service is functioning end-to-end. |
| **Logs** | Review service logs for any errors, warnings, or unexpected behavior. |
| **Rollback** | If issues are found, roll back the service deployment and troubleshoot before retrying. |

---

## Post-Deployment Hygiene

Once the service is live and verified, complete the documentation loop:

1. **Git Commit** — Commit all playbook and configuration changes to the `homelab-iac` repository so the deployment is fully reproducible.
2. **Update Wiki** — Link the new runbook in `home.md` and update the `services/` section to reflect the addition.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, making the new documentation searchable.

---

## How It All Wires Together

The entire bring-up process is anchored in `~/homelab-iac`, the homelab's single source of truth for infrastructure state. Ansible playbooks under `playbooks/` define exactly what gets installed, configured, and started on each node. The `--check --diff` dry-run pattern ensures no surprise mutations. Services land in `/opt/<service>`, run under systemd (or OpenRC), and are verified via standard status and log commands. After deployment, changes are committed to Git, documented in the wiki, and indexed into the RAG system — closing the loop from infrastructure change to searchable knowledge.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:07 PM EST.*
