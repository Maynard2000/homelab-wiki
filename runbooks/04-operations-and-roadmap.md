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
| **2 — Scout** | `z170n` | `192.168.1.103:8080` | `Qwen2.5-Coder-14B` | Receives the compact map and user task. Identifies only the minimal target files and line ranges (e.g., `{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}`). `mapper_client.slice_lines()` extracts numbered code slices, returning full files when ≤ 140 lines to preserve surrounding block context. |
| **3 — Surgeon** | `agx-orin` | `192.168.1.128:8080` | `Qwen2.5-32B` | Receives the Contract Map and exact code slices. Generates verbatim `search`/`replace` hunks (`{"summary": "...", "edits": [...]}`). Includes a 1-shot automatic self-heal retry if a search block fails to match on pass 1. |
| **4 — Sandbox Verification** | `ai-master` → `orin-nano` | — | — | `verify_and_diff_edits()` copies the repo into `/tmp/raphael_surgery_*`, applies edits using whitespace-tolerant span matching with automatic indentation alignment, and re-POSTs the patched tree to `orin-nano:8003/map`. Rejects any patch introducing a `PYTHON_SYNTAX_ERROR` and reports broken HTML/JS/FastAPI contracts. Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`. |
| **5 — Human Approval Gate** | `ai-master` | `web.py` + `static/app.js` | — | Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading. |

### How It Is Wired Together

The pipeline is invoked via `scout_and_surgery` with a payload like `{"repo": "lab-runner" | "homelab-iac", "task": "<clear technical specification>"}`. The Surgeon stage constructs a chat completion request with a system prompt instructing the model to produce strict JSON with `search`/`replace` edits, using line-numbered code slices for reference only (line numbers are never included in the actual search/replace strings). The entire pipeline runs with a 300-second timeout and loops up to 2 attempts to allow self-healing on failed search-block matches.

---

## Sandbox Deployment Lessons Learned

These lessons are maintained in `LESSONS.md` and cover container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`).

### Quick Reference Rules

| Node | IP | Key Constraints |
|---|---|---|
| **`sandbox-pi`** | `192.168.1.99` | ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. Avoid port `8080` (already in use by a `python3` service). |
| **`appliance-pi`** | `192.168.1.167` | Alpine Linux — uses `apk` + `OpenRC` (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`. |

### Key Lessons

- **Inventory Syntax:** Always use standard YAML `all → children → sandbox / appliance` structure with SSH connection (`/home/maynard/.ssh/id_ed25519_homelab`). Never use `ansible_connection: local` — this risks executing playbooks on `ai-master` instead of the target node.
- **`host_vars` Precedence:** Stale `host_vars` files (e.g., `sandbox-pi.yml` with `ansible_connection: local`) override `hosts.yml` settings. Always check for and remove stale overrides.
- **Docker Module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings must follow `HOST:CONTAINER` format.
- **SSH Setup:** Both `sandbox-pi` and `appliance-pi` connect over passwordless SSH with `ssh-copy-id` using the homelab ed25519 key. Passwordless `sudo` and Docker are active on both nodes.
- **Pre-Flight Verification:** Always run `ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping` before running new staging playbooks.

---

## Future Projects & Planned Migrations

### OtterWiki Migration

A planned migration of the OtterWiki instance to a new node. The runbook (`migrate-otterwiki.md`) outlines four steps:

| Step | Action | Detail |
|---|---|---|
| **1** | Stop Container | `docker-compose -f /opt/otterwiki/docker-compose.yml down` on the source node |
| **2** | Sync Data | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/` to preserve UIDs and permissions |
| **3** | Update Playbooks | Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `ansible-playbook --check --diff` |
| **4** | Verify & Clean Up | Confirm `http://wiki.home` loads pages and logins correctly, then decommission the old host |

---

## Wiki Planner & Page Management

The wiki planner (`lab-runner/tools/_wiki_planner.py`) manages automated page generation and updates. Each page entry defines a `slug`, `title`, `rag_query` for knowledge retrieval, source `files` to scan, and `watch` paths that trigger regeneration. For example, the Operational Runbooks page watches `runbooks/` and pulls context from `IAC_DIR/docs/**/*.md`. The Tool Registry page watches `tools/` and auto-generates a complete tool table from `router_triage.py`. This ensures wiki pages stay synchronized with the actual codebase and infrastructure state.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:39 PM EST.*
