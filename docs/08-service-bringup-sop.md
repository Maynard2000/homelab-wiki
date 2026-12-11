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

Match the service's hardware profile to the right node. GPU workloads (e.g., LLM inference, model fine-tuning) go to `ai-master`. Lightweight network services like DNS filtering go to `pihole`. General-purpose compute lands on `maynard-ThinkPad-P53` or `maynard-Z170N-Gaming-5`. Use `sandbox` for anything experimental before promoting it.

### 2. Prepare the Directory

Create a dedicated directory on the target node under `/opt/<service>`. This keeps every service self-contained — its binaries, configs, and data live together and can be cleanly removed or backed up.

### 3. Deploy via Ansible

Write or update an Ansible playbook at `~/homelab-iac/playbooks/<service>.yml`. The playbook handles:

- **Package installation** — installs required packages via the node's native package manager.
- **Configuration templating** — renders config files from templates with node-specific variables.
- **File permissions** — sets correct ownership and permissions on binaries, configs, and data directories.

Run the playbook against the target node. Ansible's idempotency means you can re-run it safely — it only makes changes when the desired state differs from the current state.

### 4. Start and Enable the Service

Use the appropriate init system to start the service and ensure it survives reboots:

- **systemd** (most nodes): `systemctl enable --now <service>`
- **OpenRC** (Alpine-based or lightweight nodes): `rc-update add <service> default && rc-service <service> start`

### 5. Verify the Service

Confirm the service is running correctly:

- **Status check**: `systemctl status <service>` or `rc-service <service> status`
- **Log review**: `journalctl -u <service> -n 50` (systemd) or check the service's log file directly
- **Health check**: Run a service-specific health check command (e.g., `curl` against a health endpoint, `ping` for network services)

---

## Verification & Rollback

If anything looks wrong after deployment:

- **Health Check**: Run the service's health check command to verify it's functioning as expected.
- **Logs**: Review service logs for errors, warnings, or unexpected behavior.
- **Rollback**: If issues are found, revert the deployment. This typically means stopping the service, reverting config changes, and re-running the previous known-good Ansible playbook version from Git history.

---

## Post-Deployment Hygiene

Once the service is verified and running, complete these three steps to keep the homelab's documentation and knowledge base in sync:

1. **Git Commit** — Commit all playbook changes, config templates, and variable files to the `homelab-iac` repository. This is the single source of truth for how the service is deployed.
2. **Update Wiki** — Link the new service's runbook in `home.md` and update the `services/` section so the wiki reflects the current state of the cluster.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index. This ensures the wiki's vector search can find the new documentation for future queries.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | This page *is* the SOP — a repeatable checklist so every service deploy follows the same steps with no surprises. |
| **IaC** | Infrastructure as Code | The core philosophy: all service configs live in Git as Ansible playbooks, not manual edits. Reproducible, auditable, reversible. |
| **VRAM** | Video RAM | Dedicated memory on a GPU. Critical when deploying AI/ML workloads to `ai-master` — running out causes crashes. |
| **OOM** | Out of Memory | When a process requests more RAM than is available, the OS kills it. The pre-flight memory check prevents this. |
| **DNS** | Domain Name System | The service that translates domain names to IP addresses. `pihole` handles this role with ad/tracker blocking. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform. GPU-bound workloads require CUDA-capable hardware (i.e., `ai-master`). |
| **systemd** | System Daemon | The init system and service manager on most Linux nodes. Controls starting, stopping, and enabling services at boot. |
| **OpenRC** | Open RunC | A lighter-weight init system used on some nodes (e.g., Alpine-based). Alternative to systemd for service management. |
| **RAG** | Retrieval-Augmented Generation | The system that indexes wiki content into Qdrant vectors so AI tools can search and retrieve documentation. The reindex step keeps it current. |
| **Git** | Git (version control) | The distributed version control system. All IaC changes are committed to Git, providing history, rollback, and collaboration. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:06 PM EST.*
