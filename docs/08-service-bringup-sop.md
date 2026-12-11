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
| `worker-01` | Light compute / worker tasks |

---

## Step-by-Step Procedure

### 1. Select the Target Node

Match the service's resource profile (CPU, RAM, GPU) to the right node from the inventory above. GPU-bound workloads belong on `ai-master`; lightweight DNS or proxy services fit on `pihole`.

### 2. Prepare the Service Directory

Create a dedicated directory on the selected node:

```
/opt/<service>
```

This keeps each service self-contained — its configs, data, and binaries live under one root, making cleanup and auditing straightforward.

### 3. Deploy via Ansible Playbook

All deployments are driven from the `homelab-iac` repository. The playbook for each service lives at:

```
~/homelab-iac/playbooks/<service>.yml
```

Run the playbook against the target node. Ansible handles file templating, package installation, user creation, and configuration — all idempotently. Re-running the playbook on an already-deployed service should produce no changes if nothing has drifted.

### 4. Start and Enable the Service

Ensure the service is started and enabled at boot using the appropriate init system:

- **systemd** — most nodes use `systemctl enable --now <service>`
- **OpenRC** — some lightweight or embedded nodes (e.g., certain edge devices) use `rc-service` / `rc-update`

### 5. Verify the Service

Check that the service is running correctly:

- **Status check:** `systemctl status <service>` (or OpenRC equivalent)
- **Log review:** `journalctl -u <service>` to scan for errors or warnings
- **Health check:** Run any service-specific health check command (e.g., `curl` against a health endpoint)

---

## Verification & Rollback

If the service fails verification:

1. **Review logs** — `journalctl -u <service> -e` for the most recent errors.
2. **Rollback** — Revert the deployment. Since everything is IaC-driven, this means reverting the Ansible playbook changes and re-running, or manually stopping and disabling the service.
3. **Troubleshoot** — Identify the root cause before re-attempting deployment.

---

## Post-Deployment Hygiene

Once the service is verified and running, complete these three steps to keep the homelab's knowledge base and RAG index current:

1. **Git Commit** — Commit all playbook and configuration changes to the `homelab-iac` repository.
2. **Update Wiki** — Link the new runbook in `home.md` and update the `services/` section of the wiki.
3. **Reindex RAG** — Run `wiki_manage` with `action="reindex"` to update the Qdrant vector store so the new service documentation is searchable via RAG.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | This document is the SOP — a repeatable checklist so every service bring-up follows the same proven steps. |
| **IaC** | Infrastructure as Code | The core philosophy: all service configs live in Ansible playbooks in Git, not manual edits. Ensures reproducibility and auditability. |
| **VRAM** | Video RAM | Dedicated memory on a GPU. Critical when deploying AI/ML workloads to `ai-master` — running out causes crashes. |
| **OOM** | Out of Memory | A kill event when a process exceeds available RAM. The memory budget check prevents this. |
| **DNS** | Domain Name System | The service running on `pihole` — translates domain names to IP addresses and can block unwanted domains. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform. GPU-bound workloads requiring CUDA must go to nodes with NVIDIA GPUs. |
| **RAG** | Retrieval-Augmented Generation | The system that indexes wiki content into Qdrant for semantic search. Post-deployment reindexing keeps it current. |
| **IaC Repo** | Infrastructure-as-Code Repository | `~/homelab-iac` — the Git repository containing all Ansible playbooks and service definitions. |
| **systemd** | System Daemon | The default init system on most Linux nodes. Manages service lifecycle (start, stop, enable at boot). |
| **OpenRC** | Open RunC | A lighter-weight init system used on some embedded or minimal nodes as an alternative to systemd. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:49 AM EST.*
