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

Match the service's hardware profile to the inventory above. GPU workloads → `ai-master` or `agx-orin`. Lightweight services → `pihole` or `pi4-worker-01`.

### 2. Prepare Directory

Create the service directory on the selected node:

```
/opt/<service>
```

This is the canonical location for all service payloads, configs, and data directories.

### 3. Deploy Service via Ansible

Use the homelab-iac repository to deploy. Every service has a dedicated playbook:

```
~/homelab-iac/playbooks/<service>.yml
```

Run the playbook against the target node. Ansible handles idempotency — re-running it will not duplicate state.

### 4. Start & Enable Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — most nodes (`systemctl enable --now <service>`)
- **OpenRC** — Alpine-based or minimal nodes (`rc-service <service> start`)

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

- `systemctl status <service>` or `rc-service <service> status`
- Review `journalctl -u <service>` or `/var/log/<service>/` for errors

---

## Verification & Rollback

| Phase | Action |
|---|---|
| **Health Check** | Run a health check command to verify the service is functioning |
| **Logs** | Review service logs for any errors or warnings |
| **Rollback** | If issues are found, rollback the deployment and troubleshoot |

If a service fails verification, do not leave it in a broken state. Roll back the Ansible changes, investigate logs, and re-deploy once the root cause is resolved.

---

## Post-Deployment Hygiene

After a successful deployment, complete three housekeeping steps:

1. **Git Commit** — Commit all changes to the `homelab-iac` repository so the deployment is reproducible and tracked.
2. **Update Wiki** — Link the runbook in `home.md` and update the `services/` section to reflect the new service.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, ensuring the new service is discoverable via search.

---

## Quick Reference: Deployment Flow

```
Pre-Flight Check
  → Select Node
    → Create /opt/<service>
      → Run Ansible playbook (~/homelab-iac/playbooks/<service>.yml)
        → Start & Enable (systemd / OpenRC)
          → Verify (status + logs)
            → Post-Deploy (git commit, wiki update, reindex)
```

Every step is designed to be **idempotent and reversible**. If any step fails, stop, roll back, and fix before proceeding. No surprises, no drift.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:02 AM EST.*
