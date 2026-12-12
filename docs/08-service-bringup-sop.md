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

Match the service's hardware profile (CPU, RAM, GPU, storage) against the node inventory above. GPU-bound AI/ML workloads belong on `ai-master`. Lightweight infrastructure services like DNS or reverse proxies go on `pihole`. General-purpose compute lands on `maynard-ThinkPad-P53`, `maynard-Z170N-Gaming-5`, or `worker-01`. Use `sandbox` for testing and experimentation before promoting to a production node.

### 2. Prepare Directory

Create the service directory on the selected node at `/opt/<service>`. This is the canonical location for all service installations — keeping everything under `/opt` makes cleanup, auditing, and disk-usage tracking straightforward.

### 3. Deploy Service via Ansible

Use Ansible playbooks to deploy the service. Playbooks live in the `homelab-iac` repository at:

```
~/homelab-iac/playbooks/<service>.yml
```

Every deployment is driven by these playbooks — no manual `scp`, no ad-hoc `apt install` on a live node. The playbook handles package installation, configuration templating, file placement, and any required user or group creation. Because Ansible is idempotent, re-running the playbook on an already-deployed service is safe and will only apply changes that have drifted.

### 4. Start & Enable Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — the default on most nodes. Use `systemctl enable --now <service>` to start immediately and persist across reboots.
- **OpenRC** — used on lighter or embedded nodes (e.g., `agx-orin`). Use `rc-service <service> start` and `rc-update add <service> default`.

The Ansible playbook should handle this automatically via the `systemd` or `service` module, but verify manually if the playbook is newly written.

### 5. Verify Service

Check the service status and logs to ensure it is running correctly:

- **Status:** `systemctl status <service>` (or `rc-service <service> status` on OpenRC nodes).
- **Logs:** `journalctl -u <service> -f` to follow live logs, or check `/var/log/` for services that log to files.
- **Health Check:** Run a service-specific health check command (e.g., `curl` against a health endpoint, a ping to a listening port, or a custom probe script).

---

## Verification & Rollback

If the service fails verification:

1. **Review Logs** — check `journalctl` output and application logs for errors or warnings.
2. **Rollback** — revert the deployment. Since everything is managed via Ansible, rollback means reverting the playbook changes in `homelab-iac` and re-running the playbook to restore the previous state. If the service was newly added, disable and remove it: `systemctl disable --now <service>` and clean up `/opt/<service>`.
3. **Troubleshoot** — identify the root cause (port conflict, missing dependency, resource exhaustion) before re-attempting.

---

## Post-Deployment Hygiene

Once the service is verified and running:

1. **Git Commit** — commit all changes to the `homelab-iac` repository. This includes the new playbook, any inventory updates, and variable files.
2. **Update Wiki** — link the runbook in `home.md` and update the `services/` section of the wiki to reflect the new service.
3. **Reindex** — run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, ensuring the new service documentation is searchable via the wiki's retrieval-augmented generation pipeline.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | This entire page is an SOP — a documented, repeatable process that eliminates guesswork when deploying services. |
| **IaC** | Infrastructure as Code | The core philosophy: all infrastructure is defined in code (Ansible playbooks in `homelab-iac`), not configured by hand. This makes deployments reproducible, version-controlled, and auditable. |
| **VRAM** | Video RAM | Dedicated memory on a GPU. Critical when deploying AI/ML workloads on `ai-master` — insufficient VRAM causes model loading failures or OOM kills. |
| **OOM** | Out of Memory | A condition (and common Linux kernel action) where a process is terminated because the system ran out of RAM. The pre-flight memory budget check prevents this. |
| **RAG** | Retrieval-Augmented Generation | The system that indexes wiki content into a Qdrant vector database so the AI assistant can search and retrieve documentation. The post-deployment reindex step keeps this current. |
| **DNS** | Domain Name System | The service running on `pihole` — translates domain names to IP addresses. Pi-hole adds DNS-level ad and tracker blocking on top. |
| **GPU** | Graphics Processing Unit | Specialized hardware for parallel computation. Required for AI/ML inference workloads; only certain nodes (`ai-master`, `agx-orin`) have GPU capability. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's parallel computing platform and API. Workloads requiring CUDA can only run on nodes with NVIDIA GPUs. |
| **systemd** | System Daemon | The default init system and service manager on most Linux nodes. Controls how services start, stop, restart, and persist across reboots. |
| **OpenRC** | Open RunC | A dependency-based init system used on lighter/embedded nodes like `agx-orin` as an alternative to systemd. |
| **YAML** | YAML Ain't Markup Language | The file format used for Ansible playbooks (`.yml`). Human-readable, indentation-based syntax for defining automation tasks. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:51 AM EST.*
