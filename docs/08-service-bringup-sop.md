# Service Bring-Up Standard Operating Procedure

## Purpose & Scope

This SOP defines the repeatable, zero-surprise process for deploying a new service onto the homelab cluster. It covers every node and service that requires manual setup — from a lightweight DNS sinkhole on `pihole` to a GPU-bound inference workload on `ai-master` or a web application on `sandbox`. The core philosophy is **Infrastructure-as-Code (IaC) first**: every service is deployed via reproducible, idempotent Ansible playbooks stored in `~/homelab-iac`, never through one-off manual edits.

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

Choose a node from the homelab inventory based on the service's hardware requirements. Compute-heavy workloads go to dedicated compute nodes; DNS, proxy, and infrastructure roles go to infra nodes.

| Node | Typical Role |
|---|---|
| `pihole` | DNS / network infrastructure |
| `maynard-ThinkPad-P53` | General-purpose compute |
| `sandbox` | Testing, experimentation |
| `ai-master` | GPU-bound AI/ML workloads |
| `maynard-Z170N-Gaming-5` | General-purpose compute |
| `agx-orin` | Edge / embedded compute |
| `appliance` | Dedicated appliance role |
| `worker-01` | Light compute / background tasks |

---

## Step-by-Step Procedure

### 1. Select Node

Match the service's hardware requirements (CPU, RAM, GPU) to the appropriate node from the inventory above. GPU-bound workloads (e.g., LLM inference) belong on `ai-master` or `agx-orin`. Lightweight network services (DNS, reverse proxy) go to `pihole` or `appliance`.

### 2. Prepare Directory

Create the service directory on the selected node at the standard path:

```
/opt/<service>
```

This keeps all service artifacts in a predictable, auditable location.

### 3. Deploy Service via Ansible

Use the homelab-iac repository's playbooks to deploy:

```
~/homelab-iac/playbooks/<service>.yml
```

Ansible ensures the deployment is **idempotent** — running the playbook multiple times produces the same result without side effects. This is the single source of truth for how each service is configured.

### 4. Start & Enable Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — most nodes run systemd; use `systemctl enable --now <service>`
- **OpenRC** — used on lighter/embedded nodes (e.g., some edge devices); use `rc-service <service> start && rc-update add <service> default`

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
| **Health Check** | Run a service-specific health check command |
| **Logs** | Review service logs for errors or warnings |
| **Rollback** | If issues are found, revert the deployment and troubleshoot |

If a service fails verification, roll back the deployment immediately. Do not leave broken services running. Troubleshoot in a staging context (e.g., on `sandbox`) before re-attempting.

---

## Post-Deployment Hygiene

After a successful deployment, complete three housekeeping steps:

1. **Git Commit** — Commit all changes to the `homelab-iac` repository so the deployment is reproducible and auditable.
2. **Update Wiki** — Link the new runbook in `home.md` and update the `services/` section of the wiki.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, ensuring the new service documentation is searchable via retrieval-augmented generation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | This document is the SOP — a repeatable checklist that eliminates guesswork during deployments. |
| **IaC** | Infrastructure as Code | The core philosophy: all service configs live in Ansible playbooks in Git, not manual edits. |
| **VRAM** | Video Random-Access Memory | GPU memory; critical when deploying AI/ML workloads to `ai-master` or `agx-orin`. |
| **OOM** | Out of Memory | A kill event when a process exceeds available RAM; the pre-flight memory check prevents this. |
| **DNS** | Domain Name System | The service running on `pihole` — resolves domain names and can block ads/malware. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; workloads requiring CUDA must target GPU-capable nodes. |
| **RAG** | Retrieval-Augmented Generation | The system that indexes wiki content into Qdrant for semantic search; updated via `wiki_manage` reindex. |
| **YML** | YAML Ain't Markup Language | The file format for Ansible playbooks (`.yml` files in `~/homelab-iac/playbooks/`). |
| **GPU** | Graphics Processing Unit | Specialized hardware for parallel workloads; determines which nodes can run AI inference. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:34 AM EST.*
