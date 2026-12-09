# Service Bring-Up Standard Operating Procedure

## Purpose & Scope

This SOP defines the repeatable, zero-surprise process for deploying a new service onto the homelab cluster. It covers every node and service that requires manual setup — from a lightweight DNS sinkhole on `pihole` to a GPU-bound inference workload on `ai-master` or a web application on `sandbox`. The core philosophy is **Infrastructure-as-Code first**: every service is deployed via reproducible, idempotent Ansible playbooks stored in `~/homelab-iac`, never through one-off manual edits.

---

## Pre-Flight Checklist

Before touching a single command, validate four things:

| Check | What to Verify | Why It Matters |
|---|---|---|
| **Node Selection** | Target node has the required hardware profile? | Prevents deploying a CUDA workload to a Pi 4. |
| **Memory / VRAM Budget** | Enough free memory (and VRAM if GPU-bound)? | Avoids OOM kills and resource contention. |
| **Port Availability** | Required ports are free on the target node? | Prevents port collisions that break services. |
| **Secrets Handling** | Credentials, API keys, tokens managed securely? | No plaintext secrets in repos or shell history. |

---

## Node Inventory

Choose a node from the homelab inventory based on the service's hardware requirements. Compute-heavy workloads go to dedicated compute nodes; DNS, proxy, and PXE roles go to infra nodes.

| Node | Typical Role |
|---|---|
| `pihole` | DNS / network infrastructure |
| `maynard-ThinkPad-P53` | General-purpose compute |
| `sandbox` | Testing, experimentation |
| `ai-master` | GPU-bound AI/ML workloads |
| `maynard-Z170N-Gaming-5` | General-purpose compute |
| `agx-orin` | Edge / embedded compute |
| `appliance` | Dedicated appliance role |
| `pi4-worker-01` | Light compute / worker tasks |

---

## Step-by-Step Procedure

### 1. Select Node

Match the service's hardware profile (CPU, RAM, GPU, storage) to the appropriate node from the inventory above. When in doubt, prefer `sandbox` for testing before promoting to a production node.

### 2. Prepare Directory

Create the service directory on the selected node:

```
/opt/<service>
```

This is the canonical location for all service installations. Keep the directory structure clean — binaries, configs, and data should be separated where possible.

### 3. Deploy Service via Ansible

All deployments are driven by Ansible playbooks stored in the `homelab-iac` repository:

```
~/homelab-iac/playbooks/<service>.yml
```

Run the playbook against the target node. Playbooks are idempotent — safe to re-run without side effects.

### 4. Start & Enable Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — most nodes use `systemctl enable --now <service>`
- **OpenRC** — some lightweight/embedded nodes (e.g., `agx-orin`) may use `rc-service` / `rc-update`

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50
```

---

## Verification & Rollback

| Action | Command / Step |
|---|---|
| **Health Check** | Run a health check command to verify the service is functioning. |
| **Logs** | Review service logs for errors or warnings. |
| **Rollback** | If issues are found, revert the deployment and troubleshoot. |

If a service fails verification, do not leave it in a broken state. Roll back the Ansible deployment, investigate the failure, and re-attempt only after the root cause is understood.

---

## Post-Deployment Hygiene

After a successful deployment, complete these three steps to keep the homelab self-documenting and indexable:

1. **Git Commit** — Commit all changes to the `homelab-iac` repository so the deployment is reproducible and auditable.
2. **Update Wiki** — Link the runbook in `home.md` and update the `services/` section with the new service's details (port, node, health check endpoint).
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index so the new service documentation is searchable.

---

## Quick Reference

| Phase | Key Action |
|---|---|
| Pre-flight | Validate node, resources, ports, secrets |
| Deploy | Ansible playbook → `/opt/<service>` |
| Verify | Health check + log review |
| Hygiene | Git commit, wiki update, RAG reindex |

This SOP ensures every service lands cleanly, is documented, and can be rolled back if needed — no surprises, no snowflake servers.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:21 PM EST.*
