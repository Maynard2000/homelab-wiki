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

Run it with `--check --diff` first to preview changes without mutating node state. Only after the dry-run looks correct, execute the playbook for real. This two-phase approach (dry-run → live) is a hard rule — never skip the check pass.

### 4. Start & Enable the Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — the default on most nodes. Use `systemctl enable --now <service>` to start immediately and persist across reboots.
- **OpenRC** — used on lighter or non-standard nodes. Use `rc-service <service> start && rc-update add <service> default`.

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50 --no-pager
```

Look for clean startup, no error-level log lines, and the expected listening ports.

---

## Verification & Rollback

| Phase | Action |
|---|---|
| **Health Check** | Run a service-specific health check command (e.g., `curl` against a health endpoint, `ping`, or a custom probe script) to verify the service is functioning end-to-end. |
| **Logs** | Review service logs for any errors, warnings, or unexpected behavior. |
| **Rollback** | If issues are found, revert the deployment. This means disabling and stopping the service, removing the `/opt/<service>` directory, and reverting any Ansible-applied changes. Troubleshoot before re-attempting. |

---

## Post-Deployment Hygiene

Once the service is live and verified, close the loop:

1. **Git Commit** — Commit all playbook changes, inventory updates, and configuration files to the `homelab-iac` repository. The repo is the single source of truth; uncommitted changes are lost work.
2. **Update Wiki** — Link the new service's runbook in `home.md` and update the `services/` section so the wiki reflects the current state of the cluster.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, ensuring the new documentation is searchable and available to lab-runner's knowledge retrieval.

---

## How It All Wires Together

The entire bring-up process is anchored in `~/homelab-iac`, the homelab's Infrastructure-as-Code repository. Ansible playbooks (`playbooks/<service>.yml`) define every service's installation, configuration, and systemd unit setup. Node selection is driven by the hardware inventory maintained in `homelab-iac/hardware/`, where each node has a YAML file (e.g., `maynardThinkPadP53.yaml`) capturing its specs — these are auto-refreshed by `discover_nodes.py` when new nodes are detected on the network. The SOP itself lives as a runbook at `homelab-iac/docs/runbooks/service-bringup-sop.md`, following the standard runbook structure: Purpose & Scope → Pre-Flight Checklist → Step-by-Step Procedure → Verification & Rollback → Post-Deployment Hygiene. This structure is enforced by `lab-runner/SKILLS.md`, which mandates that every runbook follow these exact sections so they remain consistent, scannable, and actionable.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:43 UTC.*
