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

Match the service's hardware profile to the inventory above. GPU-bound workloads (LLM inference, image generation) go to `ai-master`. Lightweight network services (DNS, reverse proxy) go to `pihole`. General-purpose compute lands on `maynard-ThinkPad-P53`, `maynard-Z170N-Gaming-5`, or `worker-01`. Use `sandbox` for anything experimental before promoting to production.

### 2. Prepare the Directory

Create a dedicated directory on the target node under `/opt/<service>`. This keeps every service self-contained — its configs, data, and binaries live together and are easy to back up or tear down.

```bash
ssh <target-node> "sudo mkdir -p /opt/<service> && sudo chown $USER /opt/<service>"
```

### 3. Deploy via Ansible

Write or update the service's playbook in the IaC repo:

```
~/homelab-iac/playbooks/<service>.yml
```

Run it against the target node:

```bash
cd ~/homelab-iac
ansible-playbook playbooks/<service>.yml --limit <target-node>
```

Ansible handles file templating, package installation, user creation, and configuration — all idempotently. Re-running the playbook on an already-configured node should produce zero changes.

### 4. Start and Enable the Service

Ensure the service is running and will survive reboots. Most homelab nodes use **systemd**; some lightweight or embedded nodes (e.g., `agx-orin`) may use **OpenRC**.

```bash
# systemd (most nodes)
sudo systemctl enable --now <service>

# OpenRC (if applicable)
sudo rc-service <service> start
sudo rc-update add <service> default
```

### 5. Verify the Service

Check that the service is healthy:

- **Status:** `systemctl status <service>` — confirm it's `active (running)`.
- **Logs:** `journalctl -u <service> -f` — watch for errors, warnings, or unexpected restarts.
- **Health check:** Run any service-specific health endpoint or CLI probe (e.g., `curl http://localhost:<port>/health`).

---

## Verification & Rollback

If the service fails verification:

1. **Rollback:** Revert the Ansible playbook changes, re-run the playbook to restore the previous state, or manually remove `/opt/<service>` and disable the systemd unit.
2. **Troubleshoot:** Check logs, verify port availability, confirm resource budgets, and re-examine secrets handling.
3. **Document:** Note the failure cause in the runbook so the next person doesn't repeat the mistake.

---

## Post-Deployment Hygiene

Once the service is verified and stable, complete the paperwork:

| Action | Command / Location |
|---|---|
| **Git commit** | Commit all playbook and config changes to `homelab-iac` |
| **Update wiki** | Link the runbook in `home.md` and update the `services/` section |
| **Reindex RAG** | Run `wiki_manage` with `action="reindex"` to update the Qdrant vector index |

The reindex step ensures the new service's documentation is searchable via the homelab's RAG pipeline, so future queries about the service return accurate, up-to-date results.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | This document — a repeatable checklist so every service deployment follows the same proven steps. |
| **IaC** | Infrastructure as Code | The philosophy that all server configs live in version-controlled code (Ansible playbooks), not manual edits. |
| **RAM** | Random Access Memory | Services must fit within available memory; exceeding it causes OOM kills. |
| **VRAM** | Video RAM (GPU memory) | GPU-bound services on `ai-master` need dedicated VRAM budgeting separate from system RAM. |
| **OOM** | Out of Memory | The kernel's kill signal when a process exceeds available RAM — a common failure mode if budgets aren't checked. |
| **DNS** | Domain Name System | The `pihole` node's role — resolving domain names to IPs; a foundational network service. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; workloads requiring it must target GPU-capable nodes. |
| **systemd** | System Daemon | The init system and service manager on most homelab nodes; controls starting, stopping, and enabling services. |
| **OpenRC** | Open RunC | An alternative init system used on some lighter or embedded nodes like `agx-orin`. |
| **RAG** | Retrieval-Augmented Generation | The homelab's AI pipeline that indexes wiki content into Qdrant for semantic search; post-deploy reindexing keeps it current. |
| **GPU** | Graphics Processing Unit | Specialized hardware for parallel compute; determines which nodes can run AI/ML workloads. |
| **CLI** | Command-Line Interface | The primary interaction method for Ansible, systemctl, and other homelab tools. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:37 PM EST.*
