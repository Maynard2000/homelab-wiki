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

### 1. Select the Target Node

Match the service's hardware profile (CPU, RAM, GPU) against the node inventory above. GPU-bound workloads (e.g., LLM inference) belong on `ai-master`. Lightweight network services (DNS, DHCP) belong on `pihole`. General-purpose compute lands on `maynard-ThinkPad-P53`, `maynard-Z170N-Gaming-5`, or `worker-01`. Use `sandbox` for anything experimental before promoting to a production node.

### 2. Prepare the Service Directory

Create a dedicated directory on the target node:

```
/opt/<service>
```

This keeps every service self-contained — its configs, data, and binaries live under one path, making cleanup and auditing straightforward.

### 3. Deploy via Ansible Playbook

Write or update the service's Ansible playbook in the IaC repository:

```
~/homelab-iac/playbooks/<service>.yml
```

Run the playbook against the target node. Ansible handles file templating, package installation, user creation, and configuration management idempotently — running it twice produces the same result without side effects.

### 4. Start and Enable the Service

Ensure the service is started and **enabled** so it survives reboots. The homelab uses two init systems depending on the node:

- **systemd** — primary init system on most nodes (Ubuntu, Fedora-based). Use `systemctl enable --now <service>`.
- **OpenRC** — used on Alpine-based or lightweight nodes. Use `rc-update add <service> default && rc-service <service> start`.

### 5. Verify the Service

Check that the service is running correctly:

- **Status check:** `systemctl status <service>` (or `rc-service <service> status`).
- **Log review:** `journalctl -u <service>` or `/var/log/<service>/` for errors or warnings.
- **Functional test:** Run a service-specific health check (e.g., `curl` against an API endpoint, `dig` against DNS).

---

## Verification & Rollback

If the service fails verification:

1. **Health Check** — Run the service's health check command to confirm the failure.
2. **Logs** — Review service logs for error messages, stack traces, or resource warnings.
3. **Rollback** — Revert the deployment. Since everything is IaC-managed, rollback means reverting the Ansible playbook changes in Git and re-running the previous version. Never patch a running service by hand — fix the playbook, then redeploy.

---

## Post-Deployment Hygiene

Once the service is verified and stable, complete these three steps:

1. **Git Commit** — Commit all playbook changes to the `homelab-iac` repository. This is your single source of truth for how the service is configured.
2. **Update Wiki** — Link the new service's runbook in `home.md` and update the `services/` section so the wiki stays in sync with reality.
3. **Reindex RAG** — Run `wiki_manage` with `action="reindex"` to update the Qdrant vector index. This ensures the wiki's RAG (Retrieval-Augmented Generation) search can surface the new documentation when you or your AI assistant query it later.

---

## Data Flow Summary

```
Ansible Playbook (~/homelab-iac/playbooks/)
  └─► Target Node (/opt/<service>)
        └─► systemd / OpenRC unit
              └─► Running Service
                    └─► Health Check + Logs
                          └─► Git Commit → Wiki Update → Qdrant Reindex
```

Every deployment follows this linear pipeline: **IaC repo → node → init system → running service → verification → documentation**. No shortcuts, no snowflake servers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | This page is an SOP — a repeatable checklist that eliminates guesswork during deployments. |
| **IaC** | Infrastructure as Code | The core philosophy: all service configs live in Git-managed Ansible playbooks, not manual edits. |
| **RAM** | Random Access Memory | Must be budgeted before deploying; insufficient RAM causes OOM kills. |
| **VRAM** | Video RAM (GPU Memory) | Critical for GPU-bound workloads on `ai-master`; exceeding it crashes inference. |
| **OOM** | Out of Memory | The kernel's OOM killer terminates processes when RAM is exhausted — a common failure mode if budgets aren't checked. |
| **DNS** | Domain Name System | The service running on `pihole`; resolves domain names to IPs across the network. |
| **GPU** | Graphics Processing Unit | Required for AI/ML workloads; only available on specific nodes like `ai-master`. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; workloads requiring CUDA must target GPU-equipped nodes. |
| **API** | Application Programming Interface | Services expose APIs; health checks often involve hitting an API endpoint. |
| **RAG** | Retrieval-Augmented Generation | The wiki's search system uses Qdrant vector DB to retrieve relevant docs for AI queries. |
| **systemd** | System Daemon | The primary init system on most homelab nodes; manages service lifecycle (start, stop, enable). |
| **OpenRC** | Open RunC | Alternative init system used on lightweight/Alpine-based nodes. |
| **YML** | YAML Ain't Markup Language | File format for Ansible playbooks (`<service>.yml`). |
| **Git** | Git (version control) | Tracks all IaC changes; rollback is done by reverting commits. |
| **Qdrant** | Qdrant (vector database) | Stores wiki embeddings for RAG search; must be reindexed after wiki updates. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:22 PM EST.*
