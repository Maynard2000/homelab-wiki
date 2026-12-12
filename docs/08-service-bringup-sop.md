# Service Bring-Up Standard Operating Procedure

## Purpose & Scope

This SOP defines the repeatable, zero-surprise process for deploying a new service onto the homelab cluster. It applies to **all nodes and services that require manual setup** — from a lightweight DNS sinkhole on `pihole` to a GPU-bound inference workload on `ai-master`. The core philosophy is **Infrastructure-as-Code (IaC) first**: every service is deployed via reproducible, idempotent Ansible playbooks stored in `~/homelab-iac`, never through one-off manual edits.

---

## Pre-Flight Checklist

Before touching a single command, validate four things:

| Check | What to Verify | Why It Matters |
|---|---|---|
| **Node Selection** | Target node has the required hardware profile? | Prevents deploying a CUDA workload to a Pi 4. |
| **Memory / VRAM Budget** | Enough free RAM (and VRAM if GPU-bound)? | Avoids OOM kills and resource contention. |
| **Port Availability** | Required ports are free on the target node? | Prevents port collisions that break services. |
| **Secrets Handling** | Credentials, API keys, tokens managed securely? | No plaintext secrets in repos or shell history. |

---

## Node Inventory

Choose a node based on the service's hardware requirements. Compute-heavy workloads go to dedicated compute nodes; DNS, proxy, and infrastructure roles go to infra nodes.

| Node | Typical Role |
|---|---|
| `pihole` | DNS / network infrastructure |
| `maynard-ThinkPad-P53` | General-purpose compute |
| `sandbox` | Testing, experimentation |
| `ai-master` | GPU-bound AI/ML workloads |
| `maynard-Z170N-Gaming-5` | General-purpose compute |
| `agx-orin` | Edge / embedded compute |
| `appliance` | Dedicated appliance role |
| `worker-01` | Light compute tasks |

---

## Step-by-Step Procedure

### 1. Select the Node

Match the service's hardware profile (CPU, RAM, GPU) against the inventory above. GPU-bound AI/ML workloads belong on `ai-master` or `agx-orin`; lightweight infra services like DNS go to `pihole`.

### 2. Prepare the Directory

Create the service directory on the selected node at the standard path:

```
/opt/<service>
```

This keeps all service artifacts in a predictable, auditable location.

### 3. Deploy via Ansible

Use the homelab IaC repository to deploy. The playbook lives at:

```
~/homelab-iac/playbooks/<service>.yml
```

Run the playbook against the target node. Ansible handles file placement, configuration templating, dependency installation, and user/group creation — all idempotently. Re-running the playbook on an already-deployed service should produce no changes (idempotency is the safety net).

### 4. Start and Enable the Service

Ensure the service is started and **enabled** (so it survives reboots) using the appropriate init system:

- **systemd** — most nodes use `systemctl enable --now <service>`
- **OpenRC** — some lighter/embedded nodes (e.g., `agx-orin`) may use `rc-service` / `rc-update`

### 5. Verify the Service

Check service status and logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50
```

---

## Verification & Rollback

| Phase | Action |
|---|---|
| **Health Check** | Run a health check command or curl the service endpoint to verify it responds. |
| **Logs** | Review service logs for errors, warnings, or unexpected restarts. |
| **Rollback** | If issues are found, revert the deployment (git revert the playbook changes, re-run Ansible) and troubleshoot. |

---

## Post-Deployment Hygiene

After the service is live and verified, complete three housekeeping steps:

1. **Git Commit** — Commit all playbook and configuration changes to the `homelab-iac` repository. This is the single source of truth for the cluster's desired state.
2. **Update Wiki** — Link the new service's runbook in `home.md` and update the `services/` section so the knowledge base stays current.
3. **Reindex RAG** — Run `wiki_manage` with `action="reindex"` to update the Qdrant vector index. This ensures the RAG pipeline can surface the new service documentation in future queries.

---

## How It All Wires Together

The bring-up process follows a clean data flow:

1. **IaC repo** (`~/homelab-iac`) → defines desired state in Ansible YAML playbooks.
2. **Ansible** → pushes configuration to the target node, creates `/opt/<service>`, installs dependencies, writes systemd unit files.
3. **systemd / OpenRC** → manages the service lifecycle (start, stop, restart, enable-at-boot).
4. **Git** → records the change for auditability and rollback.
5. **Qdrant RAG index** → reindexes wiki content so AI-assisted operations (via `wiki_manage`) can reference the new service.

This loop ensures every service deployment is **reproducible, auditable, and searchable**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | This page *is* the SOP — a repeatable checklist so every service bring-up follows the same proven path. |
| **IaC** | Infrastructure as Code | The entire homelab is managed via code (Ansible playbooks in Git), not manual SSH-and-hope. IaC means reproducibility and rollback. |
| **VRAM** | Video RAM | Dedicated memory on a GPU. Critical when deploying AI/ML workloads to `ai-master` or `agx-orin`. |
| **OOM** | Out of Memory | When a process requests more RAM than available, the kernel kills it. The pre-flight memory budget check prevents this. |
| **DNS** | Domain Name System | The service running on `pihole` — resolves domain names to IPs and can act as a network-wide sinkhole. |
| **GPU** | Graphics Processing Unit | Specialized hardware for parallel compute. Required for CUDA workloads and AI inference. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's platform for GPU-accelerated computing. Relevant when selecting nodes for AI workloads. |
| **YAML** | Yet Another Markup Language | The configuration format used by Ansible playbooks. Human-readable data serialization. |
| **RAG** | Retrieval-Augmented Generation | The system that indexes wiki/docs into a vector database (Qdrant) so AI agents can retrieve relevant context. Post-deployment reindexing keeps it fresh. |
| **systemd** | System Daemon | The init system and service manager on most Linux nodes. Controls service start/stop/enable via `systemctl`. |
| **OpenRC** | Open RunCompanion | A lighter init system used on some embedded/minimal nodes (e.g., `agx-orin`) as an alternative to systemd. |
| **idempotent** | — | An operation that produces the same result whether run once or many times. Ansible playbooks are designed to be idempotent — re-running them won't break an existing deployment. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:21 AM EST.*
