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

Match the service's hardware profile (CPU, RAM, GPU) to the right node from the inventory above. GPU-bound workloads belong on `ai-master`; lightweight infra services fit on `pihole` or `appliance`.

### 2. Prepare the Directory

Create the service directory on the selected node at the standard path:

```
/opt/<service>
```

This keeps all service artifacts in a predictable, auditable location. Ansible handles directory creation idempotently — you never need to `mkdir` by hand.

### 3. Deploy via Ansible

Write or update the service's playbook in the IaC repo:

```
~/homelab-iac/playbooks/<service>.yml
```

Run the playbook against the target node. Ansible's idempotency guarantees that re-running the playbook on an already-configured node produces no unintended changes. This is the single source of truth for the service's configuration.

### 4. Start & Enable the Service

Ensure the service is started and enabled so it survives reboots. Use the appropriate init system for the node:

- **systemd** — most nodes (`systemctl enable --now <service>`)
- **OpenRC** — lighter-weight nodes (`rc-service <service> start && rc-update add <service> default`)

### 5. Verify the Service

Check the service status and review logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50
```

---

## Verification & Rollback

If the service fails to start or behaves unexpectedly:

- **Health Check:** Run a health check command (e.g., `curl` against the service's endpoint, or a dedicated health-check script) to verify the service is functioning.
- **Logs:** Review service logs for errors or warnings. Look for port conflicts, missing dependencies, or permission issues.
- **Rollback:** If issues are found, roll back the deployment. Revert the Ansible playbook changes, re-run the playbook to restore the previous state, and troubleshoot offline. Never leave a broken service running in production.

---

## Post-Deployment Hygiene

Once the service is verified and stable, complete these three steps to keep the homelab's documentation and search index current:

1. **Git Commit:** Commit all changes to the `homelab-iac` repository. This preserves the IaC audit trail and ensures the configuration is reproducible.
2. **Update Wiki:** Link the new runbook in `home.md` and update the `services/` section so the wiki reflects the current state of the cluster.
3. **Reindex:** Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index. This ensures the new service documentation is searchable via the homelab's retrieval-augmented generation pipeline.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | This page *is* the SOP — a repeatable checklist that eliminates guesswork when deploying services. |
| **IaC** | Infrastructure as Code | The core philosophy: all service configs live in Ansible playbooks in `~/homelab-iac`, not manual edits. Guarantees reproducibility and auditability. |
| **VRAM** | Video RAM | Dedicated memory on a GPU. Critical when deploying AI/ML workloads to `ai-master` — insufficient VRAM causes silent failures or crashes. |
| **OOM** | Out of Memory | A condition (and Linux kernel killer) triggered when a process exceeds available RAM. The memory budget check prevents OOM kills. |
| **DNS** | Domain Name System | The service running on `pihole` — translates domain names to IP addresses. A foundational network service. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform. GPU-bound workloads requiring CUDA must target `ai-master`, not a Pi. |
| **RAG** | Retrieval-Augmented Generation | The homelab's AI search pipeline. Post-deployment, you reindex the wiki into Qdrant so new docs are searchable via RAG. |
| **systemd** | System Daemon | The init system and service manager on most Linux nodes. Controls starting, stopping, and enabling services at boot. |
| **OpenRC** | Open RunC | A lighter-weight init system used on some nodes. Functionally similar to systemd but with different commands. |
| **Ansible** | (proper name) | The automation tool used for IaC. Playbooks are YAML files that define desired state; Ansible enforces idempotency. |
| **Qdrant** | (proper name) | The vector database powering the homelab's RAG search. Reindexing after doc updates keeps search results current. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:41 PM EST.*
