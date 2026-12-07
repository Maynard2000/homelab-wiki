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

Run the playbook with a dry-run check first to confirm idempotency and catch any drift:

```bash
ansible-playbook ~/homelab-iac/playbooks/<service>.yml --check --diff
```

Only after the check passes cleanly, execute the real deployment. This two-phase approach (check then apply) is a hard rule — never skip the `--check --diff` pass.

### 4. Start & Enable Service

Ensure the service is started and enabled using the appropriate init system. The homelab uses **systemd** on most nodes (and **OpenRC** where applicable). The standard commands are:

```bash
systemctl start <service>
systemctl enable <service>
```

This guarantees the service survives reboots and is managed under the system's native supervision.

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

```bash
systemctl status <service>
journalctl -u <service> -n 50 --no-pager
```

Look for clean startup, no error-level log lines, and the expected listening ports.

---

## Verification & Rollback

If anything looks wrong after deployment, follow this triage path:

| Action | Command / Method |
|---|---|
| **Health Check** | Run a service-specific health check command (e.g., `curl localhost:<port>/health`) to verify the service is responding. |
| **Review Logs** | Inspect service logs via `journalctl` or the service's own log directory for errors or warnings. |
| **Rollback** | If issues are found, revert the service deployment and troubleshoot. This may involve stopping the service, reverting configuration, and re-running the previous known-good Ansible state. |

---

## Post-Deployment Hygiene

Once the service is verified and stable, complete the documentation loop:

1. **Git Commit** — Commit all playbook changes and configuration to the `homelab-iac` repository. This keeps the IaC source of truth in sync with what is actually running.
2. **Update Wiki** — Link the new service's runbook in `home.md` and update the `services/` section so the wiki reflects the current state of the cluster.
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index, ensuring the new documentation is searchable and available for future reference.

---

## How It All Wires Together

The deployment pipeline follows a strict linear flow:

```
Pre-Flight Checks → Node Selection → /opt/<service> Directory
        → Ansible Playbook (--check --diff → apply)
        → systemctl start/enable
        → Verify (status + logs + health check)
        → Git commit → Wiki update → RAG reindex
```

Every service on the cluster is traceable through this chain: the Ansible playbook in `~/homelab-iac/playbooks/` defines the desired state, the `/opt/<service>` directory holds the runtime files, systemd manages the process lifecycle, and the wiki documents what was deployed and why. The `discover_nodes.py` tooling in `lab-runner` can also refresh hardware inventory specs for newly added or changed nodes, ensuring the node inventory stays current before any new service placement decisions are made.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:43 AM EST.*
