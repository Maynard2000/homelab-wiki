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

Match the service's hardware profile (CPU, RAM, GPU) against the node inventory above. GPU-bound AI/ML workloads belong on `ai-master`; lightweight DNS or proxy roles go to `pihole`. Use `sandbox` for testing and experimentation before promoting to production nodes.

### 2. Prepare the Service Directory

Create a dedicated directory on the selected node:

```
/opt/<service>
```

This keeps each service self-contained — configs, data, and binaries live under one root, making cleanup and auditing straightforward.

### 3. Deploy via Ansible Playbook

All deployments are driven from the `homelab-iac` repository. The playbook for each service lives at:

```
~/homelab-iac/playbooks/<service>.yml
```

Run the playbook against the target node. Ansible handles file templating, package installation, user creation, and configuration management in a single idempotent pass. **Never SSH in and hand-edit configs** — if it isn't in the playbook, it doesn't exist.

### 4. Start and Enable the Service

Ensure the service is started and enabled so it survives reboots. The homelab uses two init systems depending on the node:

- **systemd** — primary init system on most nodes (ThinkPad P53, Z170N, ai-master, worker-01, appliance).
- **OpenRC** — used on lighter/embedded nodes where systemd is not available.

```bash
# systemd example
sudo systemctl enable --now <service>

# OpenRC example
sudo rc-service <service> start
sudo rc-update add <service> default
```

### 5. Verify the Service

Check that the service is running correctly:

- **Status check:** `systemctl status <service>` or `rc-service <service> status`.
- **Logs:** Review service logs for errors or warnings (`journalctl -u <service>` on systemd nodes).
- **Health check:** Run any service-specific health check command (e.g., `curl` against a health endpoint, `ping` for network services).

---

## Verification & Rollback

If the service fails verification:

1. **Rollback** the deployment — revert any file changes and stop the service.
2. **Troubleshoot** — review logs, check port conflicts, verify resource availability.
3. **Redeploy** after fixing the root cause in the Ansible playbook.

Never leave a broken service running. Either fix it or tear it down completely.

---

## Post-Deployment Hygiene

Once the service is verified and stable, complete these three steps:

1. **Git Commit** — Commit all playbook changes to the `homelab-iac` repository. This is the single source of truth for how the service is configured.
2. **Update Wiki** — Link the new runbook in `home.md` and update the `services/` section so the service is discoverable.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, ensuring the new service documentation is searchable via retrieval-augmented generation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | This page is the SOP — a repeatable checklist so every service bring-up follows the same steps with no surprises. |
| **IaC** | Infrastructure as Code | The core philosophy: all service configs live in Ansible playbooks in Git, not manual edits. Reproducible, auditable, version-controlled. |
| **RAM** | Random Access Memory | Part of the pre-flight budget check — services must fit within available memory on the target node. |
| **VRAM** | Video RAM (GPU Memory) | Critical for AI/ML workloads on `ai-master`; insufficient VRAM causes model load failures. |
| **OOM** | Out of Memory | The failure mode when a service exceeds available RAM; the kernel's OOM killer terminates the process. Pre-flight checks prevent this. |
| **GPU** | Graphics Processing Unit | Hardware accelerator used for AI/ML inference; determines which nodes can run which workloads. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's parallel computing platform; CUDA workloads require NVIDIA GPUs and won't run on non-GPU nodes. |
| **DNS** | Domain Name System | The service running on `pihole` — translates domain names to IP addresses; pihole adds ad-blocking and network-level filtering. |
| **AI/ML** | Artificial Intelligence / Machine Learning | The workload category that runs on `ai-master`; requires GPU hardware and significant VRAM. |
| **RAG** | Retrieval-Augmented Generation | The system that indexes wiki content into Qdrant for semantic search; post-deployment reindexing keeps it current. |
| **API** | Application Programming Interface | Secrets handling in the pre-flight checklist covers API keys and tokens that services need to authenticate with external systems. |
| **YML** | YAML (YAML Ain't Markup Language) | The file format for Ansible playbooks (`<service>.yml`); human-readable config format that Ansible uses to define deployment steps. |
| **SSH** | Secure Shell | The protocol for remote access to nodes; the SOP discourages ad-hoc SSH edits in favor of playbook-driven changes. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:06 AM EST.*
