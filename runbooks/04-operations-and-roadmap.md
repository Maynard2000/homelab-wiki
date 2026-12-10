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

## Scout & Surgeon AST Code-Editing Workflow

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) allows Raphael to safely edit multi-file codebases across the cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 3-Tier Execution Pipeline

| Stage | Node | Role |
|---|---|---|
| **Map** | `orin-nano` (`192.168.1.116:8003`) | Packages repo, returns AST/Contract map |
| **Scout** | `z170n` (`192.168.1.103:8080`) | Identifies minimal target files/line ranges |
| **Surgeon** | `agx-orin` (`192.168.1.128:8080`) | Generates search/replace hunks |

### Pipeline Stages in Detail

1. **Stage 1 — Map:** `mapper_client.build_repo_tarball()` packages the live working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map` on `orin-nano`. Returns a compact Markdown AST/Contract map with structured line spans.
2. **Stage 2 — Scout:** `z170n` (running `Qwen2.5-Coder-14B`) receives the map and user task, identifies minimal target files and line ranges. `mapper_client.slice_lines()` extracts numbered code slices (full files when ≤ 140 lines).
3. **Stage 3 — Surgeon:** `agx-orin` (running `Qwen2.5-32B`) generates verbatim `search`/`replace` hunks with a 1-shot automatic self-heal retry if a search block fails to match.
4. **Stage 4 — Sandbox Verification & Staging:** `verify_and_diff_edits()` copies the repo to `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching, re-POSTs to `orin-nano:8003/map`, rejects patches introducing `PYTHON_SYNTAX_ERROR`, and writes verified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.
5. **Stage 5 — Human Approval Gate:** Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Sandbox Deployment Lessons

Key lessons from container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`):

- **ARM64 Compatibility:** `sandbox-pi` is ARM64 — always verify container images support `linux/arm64`.
- **Alpine Linux on `appliance-pi`:** Uses `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.
- **SSH Inventory:** Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`. Stale `host_vars` overrides can silently redirect execution to `ai-master` (`192.168.1.102`).
- **Reserved Ports:** Avoid port `8080` on `sandbox-pi` — a `python3` service already listens there. Use `8088` or higher for sandbox staging.
- **Docker Module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings must be `HOST:CONTAINER`.
- **Verification Pattern:** Check HTTP endpoints from `ai-master` via `delegate_to: localhost` to verify end-to-end LAN reachability.

---

## Future Projects

### Migrate OtterWiki

Planned migration of the OtterWiki container to a new node:

1. **Stop Container:** `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source.
2. **Sync Data:** `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/`.
3. **Update Playbooks:** Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `ansible-playbook --check --diff`.
4. **Verify & Clean Up:** Confirm `http://wiki.home` loads correctly, then decommission old host.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:13 AM EST.*
