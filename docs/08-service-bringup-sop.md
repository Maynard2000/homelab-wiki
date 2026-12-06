# Service Bring-Up Standard Operating Procedure

## Purpose & Scope

This SOP defines the repeatable, zero-surprise process for deploying a new service onto the homelab cluster. It covers every node and service that requires manual setup — from a lightweight DNS sinkhole on `pihole` to a GPU-bound inference workload on `ai-master` or a web application on `sandbox`. The core philosophy is **Infrastructure-as-Code first**: every service is deployed via reproducible, idempotent Ansible playbooks stored in `~/homelab-iac`, never through one-off manual edits.

---

## Pre-Flight Checklist

Before touching a single command, validate four things:

| Check | What to Verify | Why It Matters |
|---|---|---|
| **Node Selection** | Does the target node have the required hardware profile (CPU, RAM, GPU)? | Prevents deploying a CUDA workload to a Pi 4 or a memory-hungry service to a constrained appliance. |
| **Memory / VRAM Budget** | Is there enough free memory (and VRAM if GPU-bound) on the chosen node? | Avoids OOM kills and resource contention with existing services. |
| **Port Availability** | Are the required ports free on the target node? | Prevents port collisions that silently break existing services. |
| **Secrets Handling** | Are credentials, API keys, or tokens managed securely? | No plaintext secrets in repos or shell history. |

---

## Node Inventory

Choose a node from the homelab inventory based on the service's hardware requirements. Compute-heavy workloads go to dedicated compute nodes; DNS, proxy, and PXE roles go to infra nodes.

| Node | Typical Role |
|---|---|
| `pihole` | DNS / network infrastructure |
| `maynard-ThinkPad-P53` | General-purpose compute |
| `sandbox` | Testing, experimentation |
| `ai-master` | GPU-bound AI/ML workloads |
| `maynard-Z170N-Gaming-5` | Compute / proxy services |
| `agx-orin` | Edge compute, code drafting |
| `appliance` | Dedicated utility services |
| `pi4-worker-01` | Lightweight worker tasks |

---

## Step-by-Step Procedure

### 1. Select Node

Match the service's hardware profile against the inventory table above. Dedicated compute nodes handle heavy workloads; infra nodes handle DNS, proxy, and PXE duties.

### 2. Prepare Directory

Create the canonical service directory on the selected node:

```
/opt/<service>
```

This is the standard location for all service installations across the cluster.

### 3. Deploy Service via Ansible

Use the homelab's Infrastructure-as-Code repository to deploy. The playbook lives at:

```
~/homelab-iac/playbooks/<service>.yml
```

Run it with dry-run validation first:

```bash
ansible-playbook ~/homelab-iac/playbooks/<service>.yml --check --diff
```

Only after the check passes cleanly, execute the real deployment. This two-phase approach (check → deploy) is a hard rule — never skip the `--check --diff` pass.

### 4. Start & Enable the Service

Ensure the service is started and enabled using the appropriate init system on the target node:

- **systemd** (most nodes): `systemctl enable --now <service>`
- **OpenRC** (lighter nodes): `rc-service <service> start && rc-update add <service> default`

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50 --no-pager
```

---

## Verification & Rollback

| Phase | Action |
|---|---|
| **Health Check** | Run a service-specific health check command (e.g., `curl localhost:<port>/health`) to verify the service is responding. |
| **Logs** | Review service logs for errors or warnings. Address any issues before declaring success. |
| **Rollback** | If issues are found, roll back the deployment (revert the Ansible changes, stop and disable the service) and troubleshoot before retrying. |

---

## Post-Deployment Hygiene

Once the service is verified and stable, complete the paperwork:

1. **Git Commit** — Commit all playbook and configuration changes to the `homelab-iac` repository.
2. **Update Wiki** — Link the new runbook in `home.md` and update the `services/` section to reflect the new deployment.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index so the new service documentation is searchable.

---

## How It All Wires Together

The entire bring-up process is anchored in three layers:

| Layer | Component | Role |
|---|---|---|
| **IaC** | `~/homelab-iac/playbooks/<service>.yml` | Declarative, idempotent Ansible playbooks define every service installation. |
| **Init** | systemd / OpenRC units | Ensures services start on boot and can be managed with standard commands. |
| **Knowledge** | `homelab-iac` Git repo + wiki + Qdrant RAG index | Every change is committed, documented, and indexed for future retrieval. |

No service goes live without passing through all three layers — playbook-defined, init-managed, and documented. This is what keeps the homelab reproducible and auditable.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:50 UTC.*
