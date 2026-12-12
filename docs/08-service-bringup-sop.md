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

Match the service's hardware profile to the right node. GPU workloads (e.g., LLM inference) go to `ai-master`. Lightweight network services (DNS, reverse proxy) go to `pihole`. General-purpose workloads land on `maynard-ThinkPad-P53`, `maynard-Z170N-Gaming-5`, or `worker-01`. Use `sandbox` for anything experimental before promoting to a production node.

### 2. Prepare the Service Directory

Create a dedicated directory on the target node:

```
/opt/<service>/
```

This keeps each service self-contained — config files, data, and binaries all live under one root. Ansible handles directory creation idempotently, so re-running the playbook never clobbers existing state.

### 3. Deploy via Ansible Playbook

All deployment logic lives in `~/homelab-iac/playbooks/<service>.yml`. Run the playbook against the target node:

```bash
ansible-playbook ~/homelab-iac/playbooks/<service>.yml
```

The playbook handles package installation, configuration templating, file permissions, and any required dependencies. Because Ansible is idempotent, you can re-run it safely after config changes.

### 4. Start and Enable the Service

Ensure the service is running and will survive reboots. The homelab uses **systemd** on most nodes (and **OpenRC** on lighter/embedded systems like `agx-orin`):

```bash
systemctl enable --now <service>
```

This both starts the service immediately and registers it to launch on boot.

### 5. Verify the Service

Confirm the service is healthy:

- **Status check:** `systemctl status <service>` — confirm it's `active (running)`.
- **Logs:** `journalctl -u <service> -f` — watch for errors, warnings, or unexpected restarts.
- **Health endpoint:** If the service exposes an HTTP health check (e.g., `curl http://localhost:<port>/health`), hit it to confirm the application layer is responsive, not just the process.

---

## Verification & Rollback

If anything looks wrong after deployment:

1. **Health Check** — Run the service's health check command or endpoint.
2. **Logs** — Review service logs for errors or warnings.
3. **Rollback** — If issues are found, revert the deployment. Since everything is IaC-managed, rollback means reverting the Ansible playbook changes in `homelab-iac` and re-running the playbook to restore the previous known-good state.

---

## Post-Deployment Hygiene

Once the service is live and verified, complete these three steps to keep the homelab's knowledge base in sync:

1. **Git Commit** — Commit all changes to the `homelab-iac` repository. This ensures the deployment is fully reproducible and auditable.
2. **Update Wiki** — Link the new service's runbook in `home.md` and update the `services/` section so the wiki reflects the current state of the cluster.
3. **Reindex RAG** — Run `wiki_manage` with `action="reindex"` to update the **Qdrant** vector index. This ensures the **RAG** (Retrieval-Augmented Generation) pipeline can surface the new service documentation when you or the AI assistant query the knowledge base.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | This page *is* the SOP — a repeatable checklist so every service deployment follows the same proven path. |
| **IaC** | Infrastructure as Code | The core philosophy: all service configs live in Ansible playbooks in Git, not manual edits. Makes deployments reproducible and auditable. |
| **RAM** | Random Access Memory | Part of the pre-flight budget check — services must fit in available memory. |
| **VRAM** | Video RAM (GPU Memory) | Critical for GPU-bound workloads on `ai-master`; insufficient VRAM causes crashes. |
| **OOM** | Out of Memory | The failure mode when a service exceeds available RAM; the pre-flight checklist prevents this. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform — relevant when selecting nodes for GPU workloads. |
| **DNS** | Domain Name System | The service role of `pihole` — resolves domain names to IPs across the network. |
| **systemd** | System Daemon | The init system used on most homelab nodes to manage service lifecycle (start, stop, enable on boot). |
| **OpenRC** | Open Run Control | A lighter init system used on embedded nodes like `agx-orin` where systemd isn't available. |
| **RAG** | Retrieval-Augmented Generation | The AI pipeline that indexes wiki content into Qdrant for semantic search — updated after every deployment via `wiki_manage`. |
| **GPU** | Graphics Processing Unit | Hardware accelerator used for AI/ML workloads; determines node selection. |
| **HTTP** | HyperText Transfer Protocol | The protocol used for health check endpoints on many services. |
| **API** | Application Programming Interface | Secrets handling in the checklist covers API keys and tokens that services need to function. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:31 PM EST.*
