# Operational Runbooks & Future Roadmap

## Overview

This page documents the operational procedures, standard operating procedures (SOPs), and future project plans maintained by Raphael for the homelab cluster. It covers the Service Bringup SOP, the Scout & Surgeon AST code-editing pipeline, sandbox deployment lessons, and planned migrations.

---

## Service Bringup Standard Operating Procedure

### Purpose & Scope

The SOP governs how any new service is introduced to the homelab cluster. It applies to all nodes and services requiring manual setup.

### Pre-Flight Checklist

| Check | Detail |
|---|---|
| **Node Selection** | Choose a node based on service requirements (CPU, RAM, GPU) |
| **Memory/VRAM Budget** | Ensure the node has sufficient resources |
| **Port Availability** | Verify required ports are not in use (`ss -tulpn`) |
| **Secrets Handling** | Securely manage credentials and secrets |

### Step-by-Step Procedure

1. **Select Node** — Pick from the inventory: `pihole`, `maynard-ThinkPad-P53`, `sandbox-pi` (`192.168.1.99`), `ai-master` (`192.168.1.102`), `maynard-Z170N-Gaming-5`, `agx-orin` (`192.168.1.128`), `appliance-pi` (`192.168.1.167`), `worker-01`.
2. **Prepare Directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy Service** — Use Ansible playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start Service** — Enable via the appropriate init system (`systemd` on most nodes; `OpenRC` on Alpine-based `appliance-pi`).
5. **Verify Service** — Check status and logs.

### Verification & Rollback

- **Health Check:** Run a health check to confirm the service is functioning.
- **Logs:** Review service logs for errors or warnings.
- **Rollback:** If issues arise, roll back the deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git Commit:** Commit changes to the `homelab-iac` repository.
- **Update Wiki:** Link the runbook in `home.md` and update the `services/` section.
- **Reindex:** Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index.

---

## Scout & Surgeon AST Code-Editing Pipeline

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) enables safe multi-file code edits across the cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 5-Stage Execution Pipeline

| Stage | Node | Role |
|---|---|---|
| **Map** | `orin-nano` (`192.168.1.116:8003`) | Packages repo, returns AST/Contract map |
| **Scout** | `z170n` (`192.168.1.103:8080`) | Identifies minimal target files/line ranges |
| **Surgeon** | `agx-orin` (`192.168.1.128:8080`) | Generates search/replace hunks |
| **Verify & Stage** | `ai-master` (`192.168.1.102`) | Applies edits in `/tmp`, syntax-checks, writes diff |
| **Approval Gate** | `ai-master` (`192.168.1.102`) | Human reviews diff in web UI, approves or discards |

**Key details:**

- **Scout** runs `Qwen2.5-Coder-14B`; **Surgeon** runs `Qwen2.5-32B`.
- The Surgeon includes a 1-shot automatic self-heal retry if a search block fails to match on pass 1.
- Verified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.
- Live files are only updated after explicit user approval via `POST /api/approve-patch`, followed by automatic `reload_registry()` hot-reloading.

---

## Sandbox Lessons Learned

Key rules from `LESSONS.md`, maintained during container prototyping on `sandbox-pi` and deployments to `appliance-pi`:

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. Avoid port `8080` (already in use by a `python3` service).
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.
- **Inventory hygiene:** Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`. Stale `host_vars` overrides can silently redirect execution to `ai-master`.
- **Docker module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` format.
- **SSH:** Both sandbox and appliance nodes connect over passwordless SSH using `/home/maynard/.ssh/id_ed25519_homelab`.

---

## Future Roadmap

### OtterWiki Migration

A planned migration of the OtterWiki container to a new target node:

1. **Stop** the container on the source node (`docker-compose down`).
2. **Sync** data with `rsync -aHAX --numeric-ids` to the target.
3. **Update** Ansible playbooks (`otterwiki.yml`, `pihole.yml`) with the new target IP.
4. **Verify** that `http://wiki.home` loads correctly, then clean up the old host.

### Recent Tooling Additions

- **`reset_sandbox`** — A verified tool for immutable overlayroot resets on sandbox nodes, wired into the mutating-tools confirmation gate and validated against `homelab-iac` inventory with boot-timestamp verification.
- **Background hang-watchdog** — A 180-second watchdog integrated into task heartbeats and the ticket engine to detect and recover from hung operations.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:12 PM EST.*
