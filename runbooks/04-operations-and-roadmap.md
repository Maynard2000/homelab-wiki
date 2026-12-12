# Operational Runbooks & Future Roadmap

## Overview

This page documents the standard operating procedures, operational pipelines, and planned migrations maintained by Raphael for the homelab cluster. It covers the Service Bringup SOP, the Scout & Surgeon AST code-editing pipeline, sandbox deployment lessons, the RAG-enhanced lesson system, and the OtterWiki migration runbook.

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

### Node Inventory

| Node (`IP`) | Role / Notes |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi; container prototyping |
| `ai-master` (`192.168.1.102`) | Primary orchestrator; runs `lab-runner` |
| `z170n` (`192.168.1.103`) | Scout tier; `Qwen2.5-Coder-14B` |
| `orin-nano` (`192.168.1.116`) | Map tier; AST/contract mapper (`:8003`) |
| `agx-orin` (`192.168.1.128`) | Surgeon tier; `Qwen2.5-32B` |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux; OpenRC, no systemd |

### Step-by-Step Procedure

1. **Select Node** — Pick from the inventory above based on workload requirements.
2. **Prepare Directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy Service** — Use Ansible playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start Service** — Enable via the appropriate init system (`systemd` on most nodes, `OpenRC` on `appliance-pi`).
5. **Verify Service** — Check status and logs to confirm the service is running correctly.

### Verification & Rollback

- **Health Check:** Run a health check command to verify the service is functioning.
- **Logs:** Review service logs for errors or warnings.
- **Rollback:** If issues are found, roll back the deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git Commit:** Commit changes to the `homelab-iac` repository.
- **Update Wiki:** Link the runbook in `home.md` and update the `services/` section.
- **Reindex:** Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index.

---

## Scout & Surgeon AST Code-Editing Pipeline

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) enables Raphael to safely edit multi-file codebases across the 3-tier cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 5-Stage Execution Pipeline

| Stage | Node | What Happens |
|---|---|---|
| 1 — Map | `orin-nano` (`192.168.1.116:8003`) | Packages repo, streams to `POST /map`, returns AST/contract map |
| 2 — Scout | `z170n` (`192.168.1.103:8080`) | Identifies minimal target files and line ranges |
| 3 — Surgeon | `agx-orin` (`192.168.1.128:8080`) | Generates search/replace hunks with self-heal retry |
| 4 — Verify | `ai-master` → `orin-nano` | Applies edits in `/tmp`, re-maps, rejects syntax errors |
| 5 — Approve | `ai-master` (web UI) | Human reviews diff; files only change after approval |

**Key details:**

- **Stage 1:** `mapper_client.build_repo_tarball()` packages the working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `orin-nano`. Returns a compact Markdown AST/Contract map with structured line spans.
- **Stage 2:** Scout receives the map and user task, identifies minimal slices. `mapper_client.slice_lines()` extracts numbered code slices (full files when ≤ 140 lines to preserve context).
- **Stage 3:** Surgeon generates verbatim `search`/`replace` hunks. Includes a 1-shot automatic self-heal retry if a search block fails to match on pass 1.
- **Stage 4:** `verify_and_diff_edits()` copies the repo to `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching, re-POSTs to `orin-nano:8003/map`, and rejects patches introducing `PYTHON_SYNTAX_ERROR`. Writes verified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.
- **Stage 5:** Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons. Live files update only after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Sandbox Deployment Lessons

Key lessons from prototyping on `sandbox-pi` (`192.168.1.99`) and deploying to `appliance-pi` (`192.168.1.167`):

- **ARM64 verification:** Always confirm container images support `linux/arm64` before deploying to `sandbox-pi`.
- **Alpine Linux specifics:** `appliance-pi` uses `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.
- **SSH inventory:** Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`. Stale `host_vars` files can silently override `hosts.yml`.
- **Port conflicts:** Port `8080` is reserved on `sandbox-pi` (existing `python3` service). Use `8088` or check `ss -tulpn` first.
- **Docker module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings must be `HOST:CONTAINER`.
- **Ticket hygiene:** All resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking.

---

## OtterWiki Migration Runbook

Planned migration steps for the OtterWiki service:

1. **Stop Container on Source:** `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync Data:** `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/`
3. **Update Playbooks:** Change `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `ansible-playbook --check --diff`.
4. **Verify & Clean Up:** Confirm `http://wiki.home` loads correctly, then decommission the old host.

---

## Future Roadmap

- **OtterWiki migration** to a dedicated node (runbook above).
- **Edge/microcontroller repositories** — extending Scout & Surge

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:46 PM EST.*
