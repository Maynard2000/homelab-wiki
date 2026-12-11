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

### 1. Select Node

Based on the service requirements (CPU, RAM, GPU), pick the right node from the inventory above. Match the workload profile to the hardware — don't deploy GPU inference on a node without a discrete GPU.

### 2. Prepare Directory

Create the service directory on the selected node:

```
/opt/<service>
```

This is the canonical location for all service installations. Keeping everything under `/opt` makes cleanup, auditing, and Ansible management straightforward.

### 3. Deploy Service via Ansible

Use Ansible playbooks to deploy the service. Playbooks live in the `homelab-iac` repository:

```
~/homelab-iac/playbooks/<service>.yml
```

Every deployment is driven by a playbook — no manual `scp` or ad-hoc `apt install`. This ensures:

- **Idempotency**: Running the playbook twice produces the same result.
- **Auditability**: Every change is tracked in Git.
- **Rollback**: Revert a Git commit and re-run the playbook to undo a deployment.

### 4. Start & Enable Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — used on most nodes (Ubuntu, Fedora, etc.)
- **OpenRC** — used on lighter/embedded systems

```bash
sudo systemctl enable --now <service>
```

This guarantees the service survives reboots and starts automatically.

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
| **Rollback** | If issues are found, rollback the deployment and troubleshoot. |

Rollback strategy: revert the relevant Git commit in `homelab-iac`, re-run the playbook, and confirm the service returns to its previous state.

---

## Post-Deployment Hygiene

After a successful deployment, complete three housekeeping steps:

1. **Git Commit** — Commit all changes to the `homelab-iac` repository. This is the single source of truth for cluster configuration.
2. **Update Wiki** — Link the runbook in `home.md` and update the `services/` section so the wiki stays in sync with reality.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index. This ensures the knowledge base reflects the latest state and that AI-assisted queries can find the new service documentation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | This document *is* the SOP — a repeatable checklist so every deployment follows the same proven steps. |
| **IaC** | Infrastructure as Code | The core philosophy: all infrastructure is defined in code (Ansible playbooks in Git), not configured by hand. |
| **VRAM** | Video RAM | Dedicated memory on a GPU. Critical when deploying AI/ML workloads to `ai-master` or `agx-orin`. |
| **OOM** | Out of Memory | When a process exceeds available RAM and gets killed by the OS. The memory budget check prevents this. |
| **DNS** | Domain Name System | The service running on `pihole` — translates domain names to IP addresses and can block unwanted domains. |
| **GPU** | Graphics Processing Unit | Specialized hardware for parallel workloads like AI inference. Determines which nodes can run ML services. |
| **RAG** | Retrieval-Augmented Generation | The pattern where an AI model retrieves relevant documents before answering. The Qdrant reindex step keeps the RAG index current. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform. A CUDA workload requires an NVIDIA GPU — don't deploy it to a Pi. |
| **YAML** | YAML Ain't Markup Language | The file format used for Ansible playbooks (`.yml`). Human-readable data serialization. |
| **systemd** | System Daemon | The init system and service manager on most Linux nodes. Controls starting, stopping, and enabling services. |
| **OpenRC** | Open Run Command | An alternative init system used on lighter distributions where systemd isn't available. |
| **Qdrant** | Qdrant (vector DB) | The vector database that stores embeddings for RAG search. Reindexing after deployment keeps it in sync. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:18 AM EST.*
