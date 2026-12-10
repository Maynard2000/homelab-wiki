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

> **Note:** `worker-01` was previously named `pi4-worker-01`. The rename (commit `da25942`) propagated through telemetry metadata, triage rules, and the `homelab-iac` inventory. Always reference the node as `worker-01` going forward.

---

## Step-by-Step Procedure

### 1. Select Node

Match the service's hardware requirements (CPU, RAM, GPU) to the appropriate node from the inventory above.

### 2. Prepare Directory

Create the service directory on the selected node:

```
/opt/<service>
```

### 3. Deploy Service

Use Ansible playbooks from the `homelab-iac` repository to deploy:

```
~/homelab-iac/playbooks/<service>.yml
```

The inventory file (`inventory.ini`) in `homelab-iac` defines all target nodes and their connection details. Playbooks are idempotent — safe to re-run.

### 4. Start Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — most nodes: `systemctl enable --now <service>`
- **OpenRC** — Alpine-based containers or lightweight nodes

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50
```

---

## Verification & Rollback

| Action | Command / Method |
|---|---|
| **Health Check** | Run a service-specific health check command |
| **Logs** | Review service logs for errors or warnings |
| **Rollback** | If issues are found, revert the deployment and troubleshoot |

---

## Post-Deployment Hygiene

After a successful deployment, complete these three steps to keep the homelab self-documenting:

1. **Git Commit** — Commit all playbook and config changes to the `homelab-iac` repository.
2. **Update Wiki** — Link the runbook in `home.md` and update the `services/` section.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index so the new service is discoverable via search.

---

## Sandbox Reset Procedure

For services deployed on `sandbox`, a verified reset path exists. The `reset_sandbox` tool (added in commit `e6c5a74`) performs an **immutable overlayroot reset** — it passes the `homelab-iac` `inventory.ini` and verifies the boot timestamp changes to confirm the reset completed (commit `3aa41d3`). This tool is gated behind the mutating-tools confirmation gate (commit `e79e263`), meaning it requires explicit operator approval before execution.

---

## Operational Safeguards

Recent hardening measures relevant to service bring-up:

- **Hang Watchdog** — A 180-second background hang-watchdog is wired into task heartbeats and the ticket engine (commit `5bd72a6`). If a deployment step stalls, the watchdog will flag it automatically.
- **Tool Fence/Think Stripping** — The `create_tool` pipeline now strips fence/think markers and retries on syntax errors (commit `4cea7fc`), reducing silent failures during automated playbook generation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:26 AM EST.*
