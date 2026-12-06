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
| **1 — Map** | `orin-nano` | `192.168.1.116:8003` | — | Packages the repo (excluding `.git`, `venv`, `__pycache__`, `*.log`) via `mapper_client.build_repo_tarball()`, streams to `POST /map`, returns compact Markdown AST/Contract map with structured line spans |
| **2 — Scout** | `z170n` | `192.168.1.103:8080` | `Qwen2.5-Coder-14B` | Receives the map + user task; identifies minimal target files and line ranges (`{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}`); `mapper_client.slice_lines()` extracts numbered code slices (full files when ≤ 140 lines) |
| **3 — Surgeon** | `agx-orin` | `192.168.1.128:8080` | `Qwen2.5-32B` | Receives Contract Map + exact code slices; generates verbatim `search`/`replace` hunks (`{"summary": "...", "edits": [...]}`); includes a 1-shot automatic self-heal retry if a search block fails to match on pass 1 |
| **4 — Sandbox Verification** | `ai-master` → `orin-nano` | — | — | `verify_and_diff_edits()` copies repo to `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching and automatic indentation alignment, re-POSTs patched tree to `orin-nano:8003/map`; rejects any patch introducing `PYTHON_SYNTAX_ERROR`; reports broken HTML/JS/FastAPI contracts; writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` |
| **5 — Human Approval Gate** | `web.py` + `static/app.js` | — | — | Renders unified diff in web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`); live files updated only after explicit user approval, followed by automatic `reload_registry()` hot-reloading |

### How It Is Wired Together

- **Entry point:** `tools/scout_and_surgery.py` orchestrates the full pipeline. It is invoked with `{"repo": "lab-runner" | "homelab-iac", "task": "<spec>"}`.
- **Surgeon prompt construction:** The Surgeon receives a system-style user message containing the task, the contract map, and all sliced code blocks. Line numbers are shown as `  12 | code` for reference only and are explicitly excluded from search/replace output. The model must return strict JSON.
- **Retry logic:** The Surgeon loop runs up to 2 attempts (`for attempt in range(2)`), giving one automatic self-heal pass if the initial search blocks fail to match.
- **Client libraries:** `mapper_client.py` handles tarball packaging, map retrieval, and slice extraction. The Surgeon client uses an OpenAI-compatible chat completions interface with a 300-second timeout.

---

## Sandbox Deployment Lessons Learned

A persistent engineering log (`LESSONS.md`) maintained by Raphael on `ai-master` captures hard-won lessons from container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`).

### Quick Reference Rules

| Rule | Detail |
|---|---|
| **`sandbox-pi` architecture** | ARM64 Raspberry Pi — always verify container images support `linux/arm64` |
| **`appliance-pi` init system** | Alpine Linux (`apk` + OpenRC, no `systemd`, busybox userland) — use `community.general.apk` and `ansible.builtin.service` |
| **Inventory connection** | Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99` |

### Key Lessons

- **Reserved port `8080` on `sandbox-pi`:** An existing `python3` service listens on `0.0.0.0:8080`. Sandbox staging ports must avoid this — use `8088:80` instead. Always run `ss -tulpn` before assigning ports.
- **Docker module:** `ansible.builtin.docker_container` is invalid; use `community.docker.docker_container`. Port mappings must be `HOST:CONTAINER`.
- **`host_vars` precedence trap:** A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently overrode `hosts.yml`, causing playbooks to execute on `ai-master` instead of the target Pi. Remove stale overrides and verify with `ansible -i <inventory> sandbox -m ping` before running new playbooks.
- **SSH key setup:** Both `sandbox-pi` and `appliance-pi` connect over passwordless SSH using `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker are active on both nodes.
- **HTTP verification:** Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability.

---

## Future Projects & Planned Migrations

### OtterWiki Migration

A documented runbook (`migrate-otterwiki.md`) outlines the procedure for migrating the OtterWiki instance to a new node:

| Step | Action |
|---|---|
| **1 — Stop Container** | `docker-compose -f /opt/otterwiki/docker-compose.yml down` on the source node |
| **2 — Sync Data** | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/` to preserve UIDs and permissions |
| **3 — Update Playbooks** | Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`; verify with `ansible-playbook --check --diff` |
| **4 — Verify & Clean Up** | Confirm `http://wiki.home` loads pages and logins correctly, then decommission the old host |

### Wiki Planner & Page Management

The `_wiki_planner.py` tool in `lab-runner/tools/` manages automated wiki page generation and reindexing. It defines page slugs (e.g., `runbooks/04-operations-and-roadmap.md`), associated RAG queries, source file watches, and file lists. When source files change, the planner triggers regeneration and reindexing against the Qdrant RAG store, ensuring the wiki stays synchronized with the live codebase.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:23 UTC.*
