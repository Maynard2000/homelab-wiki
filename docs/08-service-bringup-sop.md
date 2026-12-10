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
| `worker-01` | Light compute / worker tasks |

> **Note:** `worker-01` was previously named `pi4-worker-01`. All telemetry metadata, triage references, and `inventory.ini` entries have been updated to the new name.

---

## Step-by-Step Procedure

### 1. Select Node

Match the service's resource profile (CPU, RAM, GPU) to the appropriate node from the inventory table above.

### 2. Prepare Directory

Create the service directory on the selected node:

```
/opt/<service>
```

### 3. Deploy Service via Ansible

Use the canonical Ansible playbooks in `~/homelab-iac`:

```
~/homelab-iac/playbooks/<service>.yml
```

The inventory file (`inventory.ini`) in `homelab-iac` defines all target nodes and their connection details. Always pass this inventory explicitly when running playbooks to ensure correct targeting.

### 4. Start Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — for most Linux nodes (`systemctl enable --now <service>`)
- **OpenRC** — for Alpine-based or minimal containers

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

- **Health Check:** Run a health check command to verify the service is functioning.
- **Logs:** Review service logs for any errors or warnings.
- **Rollback:** If issues are found, roll back the service deployment and troubleshoot.

---

## Post-Deployment Hygiene

After a successful deployment, complete these three steps to keep the knowledge base in sync:

| Step | Action |
|---|---|
| **Git Commit** | Commit all changes to the `homelab-iac` repository. |
| **Update Wiki** | Link the runbook in `home.md` and update the `services/` section. |
| **Reindex** | Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index. |

---

## Recent SOP Changes

Recent commits have hardened the bring-up process:

- **`reset_sandbox` tool added** — A verified tool for immutable overlayroot resets on the `sandbox` node. It passes `homelab-iac` `inventory.ini` and verifies boot timestamp changes to confirm a clean reset. This tool is now gated behind the mutating-tools confirmation gate.
- **`create_tool` hardening** — Fence/think stripping and syntax retry logic improved for safer tool creation.
- **Node rename** — `pi4-worker-01` renamed to `worker-01` across telemetry, triage, and inventory.
- **Hang-watchdog wired** — A 180-second background hang-watchdog is now integrated into task heartbeats and the ticket engine, ensuring stalled deployments are detected and surfaced.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:39 PM EST.*
