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

Create the service directory on the selected node:

```
/opt/<service>
```

This is the canonical location for all service payloads, configs, and data directories. Keeping everything under `/opt` makes cleanup, backups, and auditing straightforward.

### 3. Deploy via Ansible

Use the Ansible playbooks in the `homelab-iac` repository to deploy the service:

```
~/homelab-iac/playbooks/<service>.yml
```

Every deployment is driven by a playbook — no manual `scp` or ad-hoc `apt install`. Playbooks are idempotent, meaning you can run them repeatedly without side effects. This is the backbone of the homelab's IaC approach.

### 4. Start & Enable the Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — used on most nodes (Ubuntu, Fedora, etc.). Run `systemctl enable --now <service>`.
- **OpenRC** — used on lighter or embedded systems (e.g., Alpine-based containers or certain edge nodes). Run `rc-service <service> start && rc-update add <service> default`.

### 5. Verify the Service

Check the service status and logs to confirm it is running correctly:

- `systemctl status <service>` or `rc-service <service> status`
- `journalctl -u <service> -n 50` for recent log output
- Hit any health-check endpoints the service exposes

---

## Verification & Rollback

If the service fails verification:

1. **Health Check** — Run the service's designated health-check command or curl its health endpoint.
2. **Logs** — Review service logs for errors or warnings. Look for OOM kills, port conflicts, or missing dependencies.
3. **Rollback** — If issues are found, roll back the deployment. Revert any config changes, stop the service, and troubleshoot before re-attempting.

---

## Post-Deployment Hygiene

Once the service is verified and running:

1. **Git Commit** — Commit all playbook changes, configs, and inventory updates to the `homelab-iac` repository. This keeps the source of truth in sync with reality.
2. **Update Wiki** — Link the new service's runbook in `home.md` and update the `services/` section of the wiki so documentation stays current.
3. **Reindex RAG** — Run `wiki_manage` with `action="reindex"` to update the Qdrant vector index. This ensures the wiki's RAG pipeline can surface the new runbook for future queries.

---

## How It All Wires Together

The bring-up process is tightly coupled to the homelab's automation stack:

- **Ansible playbooks** (`~/homelab-iac/playbooks/`) are the single deployment mechanism. Each service gets its own `.yml` file.
- **systemd / OpenRC** manage service lifecycle (start, stop, enable, restart) on each node.
- **Git** is the source of truth for all infrastructure configuration. Every change is committed, reviewed, and traceable.
- **Qdrant RAG** indexes the wiki so that AI-assisted tools (like the wiki planner) can retrieve relevant runbooks and documentation on demand.

The data flow is: **write playbook → run Ansible → service starts via init system → verify → commit to Git → update wiki → reindex RAG**. This loop ensures every service is reproducible, documented, and discoverable.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | This entire page is an SOP — a repeatable checklist that eliminates guesswork during deployments. |
| **IaC** | Infrastructure as Code | The homelab's core principle: all infrastructure is defined in code (Ansible playbooks, Git), not configured by hand. |
| **RAM** | Random Access Memory | A critical resource budget check before deploying — insufficient RAM causes crashes. |
| **VRAM** | Video RAM (GPU Memory) | GPU-bound AI workloads on `ai-master` need dedicated VRAM; running out causes OOM kills. |
| **OOM** | Out of Memory | When a process exceeds available RAM/VRAM and the kernel kills it. A common failure mode for AI workloads. |
| **DNS** | Domain Name System | The service running on `pihole` — translates domain names to IP addresses. |
| **GPU** | Graphics Processing Unit | Specialized hardware for parallel workloads; required for AI/ML inference on `ai-master`. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform — workloads requiring CUDA can only run on NVIDIA-equipped nodes. |
| **API** | Application Programming Interface | Secrets handling includes API keys — credentials that let services talk to external platforms. |
| **RAG** | Retrieval-Augmented Generation | The wiki's search pipeline uses Qdrant to retrieve relevant docs. Post-deployment reindexing keeps it current. |
| **Git** | (version control system) | Tracks every infrastructure change. The `homelab-iac` repo is the single source of truth. |
| **YML** | YAML Ain't Markup Language | The file format for Ansible playbooks (`.yml`). Human-readable config syntax. |
| **SCP** | Secure Copy Protocol | A file-transfer method explicitly *avoided* in favor of Ansible — manual copies break reproducibility. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:52 PM EST.*
