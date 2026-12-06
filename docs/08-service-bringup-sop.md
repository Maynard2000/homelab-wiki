# Service Bring-Up Standard Operating Procedure

## Purpose & Scope

This SOP defines the repeatable process for bringing up a new service on the homelab cluster. It applies to **all nodes and services that require manual setup** — whether that is a lightweight DNS sinkhole on a Pi-hole, a GPU-bound inference workload on `ai-master`, or a web application on `sandbox`. The goal is zero-surprise deployments: every service lands on the right node, with the right resources, wired into the right ports, and tracked in Git.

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

## Step-by-Step Procedure

### 1. Select Node

Choose a node from the homelab inventory based on the service's hardware requirements. The current inventory includes:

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

Dedicate compute-heavy workloads to dedicated compute nodes and DNS/proxy/PXE roles to infra nodes.

### 2. Prepare Directory

Create the service directory on the selected node:

```
/opt/<service>
```

This is the canonical location for all service installations across the cluster.

### 3. Deploy Service via Ansible

Use the homelab's Infrastructure-as-Code repository to deploy. The playbook lives at:

```
~/homelab-iac/playbooks/<service>.yml
```

**Key principles:**

- **Idempotent playbooks** — every playbook must be safe to re-run without side effects.
- **Dry-run first** — always verify with `--check --diff` before executing a real deployment.
- **No one-off manual edits** — prefer reproducible Ansible over ad-hoc SSH-and-edit sessions.

### 4. Start Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — for most nodes (`systemctl enable --now <service>`).
- **OpenRC** — for Alpine-based or lightweight container nodes.

### 5. Verify Service

Check that the service is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50
```

Confirm the process is active, no errors appear in logs, and the expected ports are listening.

---

## Verification & Rollback

| Phase | Action |
|---|---|
| **Health Check** | Run a service-specific health check command (e.g., `curl` against an endpoint, a ping to a port, or a custom status script). |
| **Log Review** | Inspect service logs for errors, warnings, or unexpected behavior. |
| **Rollback** | If issues are found, revert the deployment — stop the service, remove the directory, and re-run the previous known-good Ansible state. Troubleshoot before retrying. |

---

## Post-Deployment Hygiene

Once the service is live and verified, complete the paperwork:

1. **Git Commit** — Commit all playbook changes, inventory updates, and configuration to the `homelab-iac` repository. This is the single source of truth.
2. **Update Wiki** — Link the new service's runbook in `home.md` and update the `services/` section so the knowledge base stays current.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, ensuring the new documentation is searchable.

---

## How It All Wires Together

The deployment pipeline follows a clear data flow:

```
Node Inventory (homelab-iac/inventory)
        │
        ▼
  Node Selection ──► /opt/<service> directory created
        │
        ▼
  Ansible Playbook (~/homelab-iac/playbooks/<service>.yml)
        │  verified with --check --diff
        ▼
  Service Started & Enabled (systemd / OpenRC)
        │
        ▼
  Health Check + Log Review
        │
        ▼
  Git Commit ──► Wiki Update ──► RAG Reindex
```

Every service in the homelab follows this same spine. The Ansible playbooks in `homelab-iac` are the deployment engine. The inventory files define what nodes exist and what they can run. The wiki and RAG index ensure that once a service is live, its documentation is immediately discoverable. This is Infrastructure-as-Code in practice: reproducible, auditable, and reversible.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:51 UTC.*
