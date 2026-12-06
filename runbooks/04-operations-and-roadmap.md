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

1. **Select Node** — Pick from the inventory: `pihole`, `maynard-ThinkPad-P53`, `sandbox`, `ai-master`, `maynard-Z170N-Gaming-5`, `agx-orin`, `appliance`, `pi4-worker-01`.
2. **Prepare Directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy Service** — Use Ansible playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start Service** — Enable via the appropriate init system (`systemd` or `OpenRC` on Alpine-based `appliance-pi`).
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

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) enables safe, multi-file codebase edits across the 3-tier homelab cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 3-Tier Execution Pipeline

| Stage | Node | Endpoint | Model | Role |
|---|---|---|---|---|
| **1 — Map** | `orin-nano` | `192.168.1.116:8003` | — | Packages the repo (excluding `.git`, `venv`, `__pycache__`, `*.log`) via `mapper_client.build_repo_tarball()` and streams it to `POST /map`. Returns a compact Markdown AST/Contract map plus structured line spans. |
| **2 — Scout** | `z170n` | `192.168.1.103:8080` | `Qwen2.5-Coder-14B` | Receives the compact map and user task. Identifies minimal target files and line ranges. `mapper_client.slice_lines()` extracts numbered code slices (full files when ≤ 140 lines to preserve context). |
| **3 — Surgeon** | `agx-orin` | `192.168.1.128:8080` | `Qwen2.5-32B` | Receives the Contract Map and exact code slices. Generates verbatim `search`/`replace` hunks. Includes a 1-shot automatic self-heal retry if a search block fails to match on pass 1. |
| **4 — Sandbox Verification** | `ai-master` → `orin-nano` | — | — | `verify_and_diff_edits()` copies the repo into `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching and automatic indentation alignment, re-POSTs the patched tree to `orin-nano:8003/map`. Rejects patches introducing `PYTHON_SYNTAX_ERROR` or broken HTML/JS/FastAPI contracts. Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`. |
| **5 — Human Approval Gate** | `ai-master` | `web.py` + `static/app.js` | — | Renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading. |

### How It Is Wired Together

The pipeline is invoked via `scout_and_surgery` with a JSON payload: `{"repo": "lab-runner" | "homelab-iac", "task": "<spec>"}`. The Surgeon stage constructs a chat completion request with a system prompt instructing the model to produce strict JSON (`{"summary": "...", "edits": [{"file": "...", "search": "...", "replace": "..."}]}`), embedding the task, contract map, and sliced code blocks. The request uses a 300-second timeout and loops up to 2 attempts to allow self-healing.

---

## Sandbox Deployment Lessons Learned

Lessons are logged in `LESSONS.md` and maintained by Raphael on `ai-master`.

### Key Rules

| Rule | Detail |
|---|---|
| **`sandbox-pi` (`192.168.1.99`)** | ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. |
| **`appliance-pi` (`192.168.1.167`)** | Alpine Linux (`apk` + OpenRC, no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`. |
| **Inventory connection** | Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `.99`. |
| **Reserved port** | Avoid port `8080` on `192.168.1.99` — a `python3` service already listens there. Use `8088` instead. |
| **Docker module** | Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings must be `HOST:CONTAINER`. |
| **SSH key** | Use `/home/maynard/.ssh/id_ed25519_homelab` for passwordless SSH to both sandbox and appliance nodes. |
| **`host_vars` precedence** | Stale `host_vars` files can override `hosts.yml` settings. Remove stale overrides when changing connection methods. |
| **Pre-flight ping** | Always run `ansible -i <inventory> sandbox -m ping` before executing new staging playbooks. |

---

## Future Projects & Planned Migrations

### OtterWiki Migration

A documented runbook exists for migrating the OtterWiki instance to a new node:

1. **Stop Container** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on the source node.
2. **Sync Data** — `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/` to preserve UIDs and permissions.
3. **Update Playbooks** — Change `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `ansible-playbook --check --diff`.
4. **Verify & Clean Up** — Confirm `http://wiki.home` loads correctly, then decommission the old host.

### Wiki Planner & Page Management

The `_wiki_planner.py` tool in `lab-runner/tools/` manages wiki page generation and indexing. It defines page slugs (e.g., `runbooks/04-operations-and-roadmap.md`), associated RAG queries, source file watches, and file lists. This ensures that when source files change, the corresponding wiki pages are flagged for review and reindexing via the Qdrant RAG pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:16 UTC.*
