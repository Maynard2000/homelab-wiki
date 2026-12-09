# Service Bring-Up Standard Operating Procedure

## Purpose & Scope

This SOP defines the repeatable, zero-surprise process for deploying a new service onto the homelab cluster. It covers every node and service that requires manual setup — from a lightweight DNS sinkhole on `pihole` to a GPU-bound inference workload on `ai-master` or a web application on `sandbox`. The core philosophy is **Infrastructure-as-Code first**: every service is deployed via reproducible, idempotent Ansible playbooks stored in `~/homelab-iac`, never through one-off manual edits.

---

## Pre-Flight Checklist

Before touching a single command, validate four things:

| Check | What to Verify | Why It Matters |
|---|---|---|
| **Node Selection** | Target node has the required hardware profile (CPU, RAM, GPU)? | Prevents deploying a CUDA workload to a Pi 4. |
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
| `pi4-worker-01` | Light compute / worker |

---

## Step-by-Step Procedure

### 1. Select Node

Match the service's hardware requirements to the inventory above. GPU-bound workloads (LLM inference, image generation) go to `ai-master`. Lightweight services (DNS, monitoring agents) go to `pihole` or `pi4-worker-01`.

### 2. Prepare Directory

Create the service directory on the selected node:

```
/opt/<service>
```

This is the canonical location for all service installations. Keep configuration, data, and binaries organized under this path.

### 3. Deploy Service

Use Ansible playbooks to deploy the service. All playbooks live in the `homelab-iac` repository:

```
~/homelab-iac/playbooks/<service>.yml
```

Run the playbook against the target node. Ansible handles idempotency — re-running a playbook will not duplicate or corrupt an existing installation.

### 4. Start Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — most nodes run systemd-based distros. Use `systemctl enable --now <service>`.
- **OpenRC** — some lightweight or embedded nodes (e.g., Alpine-based) use OpenRC. Use `rc-service <service> start` and `rc-update add <service> default`.

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

- `systemctl status <service>` or `rc-service <service> status`
- Review logs via `journalctl -u <service>` or `/var/log/<service>/`

---

## Verification & Rollback

| Phase | Action |
|---|---|
| **Health Check** | Run a health check command to verify the service is functioning. |
| **Logs** | Review service logs for any errors or warnings. |
| **Rollback** | If issues are found, rollback the deployment and troubleshoot. |

Rollback means reverting the Ansible playbook changes, stopping the service, and restoring any prior configuration. Always document what went wrong before tearing down.

---

## Post-Deployment Hygiene

After a successful deployment, complete three housekeeping tasks:

1. **Git Commit** — Commit all changes to the `homelab-iac` repository so the deployment is reproducible and tracked.
2. **Update Wiki** — Link the runbook in `home.md` and update the `services/` section of the wiki to reflect the new service.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index so the new service documentation is searchable.

---

## Quick Reference

| Step | Command / Path |
|---|---|
| Service directory | `/opt/<service>` |
| Ansible playbook | `~/homelab-iac/playbooks/<service>.yml` |
| Start (systemd) | `systemctl enable --now <service>` |
| Start (OpenRC) | `rc-service <service> start` |
| Reindex wiki | `wiki_manage action="reindex"` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:08 AM EST.*
