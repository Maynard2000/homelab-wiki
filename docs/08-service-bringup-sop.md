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

Run the playbook with `--check --diff` first to preview changes without mutating node state. This dry-run step is mandatory — it catches port conflicts, missing dependencies, and idempotency violations before they reach production.

### 4. Start Service

Ensure the service is started and enabled using the appropriate init system. The homelab uses **systemd** on most nodes (and **OpenRC** where applicable). The standard commands are:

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

Look for clean startup messages, no repeated error loops, and the expected listening ports.

---

## Verification & Rollback

| Action | Command / Method |
|---|---|
| **Health Check** | Run a service-specific health check command (e.g., `curl` against a health endpoint, `ping`, or a custom probe script) to verify the service is functioning. |
| **Logs** | Review service logs via `journalctl` or application-specific log files for errors or warnings. |
| **Rollback** | If issues are found, revert the deployment. This means disabling and stopping the service, removing the `/opt/<service>` directory, and reverting any Ansible-applied changes. Troubleshoot from logs before re-attempting. |

---

## Post-Deployment Hygiene

Once the service is verified and stable, complete the documentation loop:

1. **Git Commit** — Commit all playbook changes and configuration to the `homelab-iac` repository. This ensures the deployment is reproducible and auditable.
2. **Update Wiki** — Link the new service's runbook in `home.md` and update the `services/` section so the wiki reflects the current state of the cluster.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, making the new documentation searchable for future operations.

---

## How It All Wires Together

The entire bring-up process is anchored in `~/homelab-iac`, the homelab's single source of truth for infrastructure configuration. Ansible playbooks under `playbooks/` define exactly what gets installed, where, and how. The `/opt/<service>` convention keeps every service installation isolated and predictable. Systemd (or OpenRC) handles process lifecycle — start, stop, restart, enable-at-boot. The verification step closes the loop by confirming the service is actually running before you walk away. Finally, post-deployment hygiene ensures the documentation, Git history, and RAG index all stay in sync, so the next person (or the next AI-assisted session) can pick up exactly where you left off.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:41 UTC.*
