# Service Bring-Up Standard Operating Procedure

## Purpose & Scope

This SOP defines the repeatable, zero-surprise process for deploying a new service onto the homelab cluster. It covers every node and service that requires manual setup — from a lightweight DNS sinkhole on `pihole` to a GPU-bound inference workload on `ai-master` or a web application on `sandbox`. The core philosophy is **Infrastructure-as-Code first**: every service is deployed via reproducible, idempotent Ansible playbooks stored in `~/homelab-iac`, never through one-off manual edits.

---

## Pre-Flight Checklist

Before touching a single command, validate four things:

| Check | What to Verify | Why It Matters |
|---|---|---|
| **Node Selection** | Target node has the required hardware profile (CPU, RAM, GPU)? | Prevents deploying a CUDA workload to a Pi 4. |
| **Memory / VRAM Budget** | Enough free memory (and VRAM if GPU-bound)? | Avoids OOM kills and resource contention. |
| **Port Availability** | Required ports are free on the target node? | Prevents port collisions that break services. |
| **Secrets Handling** | Credentials, API keys, tokens managed securely? | No plaintext secrets in repos or shell history. |

---

## Node Inventory

Choose a node from the homelab inventory based on the service's hardware requirements. Compute-heavy workloads go to dedicated compute nodes; DNS, proxy, and PXE roles go to infra nodes.

| Node | Typical Role |
|---|---|
| `pihole` | DNS / network infrastructure |
| `maynard-ThinkPad-P53` | General-purpose compute |
| `sandbox` | Testing, experimentation |
| `ai-master` | GPU-bound AI/ML workloads |
| `maynard-Z170N-Gaming-5` | General-purpose compute |
| `agx-orin` | Edge / embedded compute |
| `appliance` | Dedicated appliance role |
| `pi4-worker-01` | Light worker / edge tasks |

---

## Step-by-Step Procedure

### 1. Select Node

Match the service's hardware profile to the inventory above. GPU-bound workloads (LLM inference, image generation) belong on `ai-master`. Lightweight network services (DNS, DHCP) belong on `pihole`. Use `sandbox` for anything experimental before promoting to production nodes.

### 2. Prepare Directory

Create the service directory on the selected node:

```
/opt/<service>
```

This is the canonical location for all service payloads, configuration files, and runtime data. Keeping everything under `/opt` simplifies backups, permissions, and teardown.

### 3. Deploy Service via Ansible

Use the homelab IaC repository to deploy. The playbook lives at:

```
~/homelab-iac/playbooks/<service>.yml
```

Run the playbook against the target node. Ansible handles file templating, package installation, user creation, and permissions — all idempotently. Never `scp` config files by hand; if it's not in the playbook, it doesn't exist.

### 4. Start & Enable the Service

Ensure the service is started and enabled using the appropriate init system:

- **systemd** — most nodes (Ubuntu, Fedora-based). Use `systemctl enable --now <service>`.
- **OpenRC** — Alpine-based containers or minimal images. Use `rc-update add <service> default && rc-service <service> start`.

### 5. Verify Service

Check the service status and logs to confirm it is running correctly:

- **Health Check:** Run a health check command (e.g., `curl localhost:<port>/health`) to verify the service responds.
- **Logs:** Review service logs (`journalctl -u <service>` or `/var/log/<service>/`) for any errors or warnings.

---

## Verification & Rollback

If the health check fails or logs show errors:

1. **Rollback** the service deployment — revert to the previous known-good state.
2. **Troubleshoot** — inspect configuration, check port conflicts, verify resource availability.
3. **Redeploy** after fixes are applied in the playbook.

Never leave a broken service running. Either fix it or tear it down.

---

## Post-Deployment Hygiene

Once the service is verified and stable, complete these three steps:

1. **Git Commit** — Commit all changes to the `homelab-iac` repository. The playbook, templates, and any variable files must be version-controlled.
2. **Update Wiki** — Link the runbook in `home.md` and update the `services/` section with the new service's details (port, node, purpose).
3. **Reindex** — Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index so the new service is discoverable via search.

---

## Quick Reference: Deployment Flow

```
Pre-Flight Check → Select Node → /opt/<service> → Ansible Playbook → Start/Enable → Health Check → Git + Wiki + Reindex
```

Every service follows this exact path. No shortcuts, no snowflake servers. If it's not in `~/homelab-iac`, it's not deployed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:14 PM EST.*
