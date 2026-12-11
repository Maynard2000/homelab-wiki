# Operational Runbooks & Future Roadmap

## Overview

This page documents the operational procedures, standard operating procedures (SOPs), and future project plans maintained by Raphael for the homelab cluster. It covers the Service Bringup SOP, the Scout & Surgeon AST code-editing pipeline, sandbox deployment lessons, the RAG-enhanced lesson system, and planned migrations.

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

1. **Select Node** — Pick from the inventory:

| Node (`IP`) | Role / Notes |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi; container prototyping |
| `ai-master` (`192.168.1.102`) | Primary orchestrator; runs `lab-runner` |
| `z170n` (`192.168.1.103`) | Scout tier; `Qwen2.5-Coder-14B` |
| `orin-nano` (`192.168.1.116`) | Map tier; AST/contract mapper (`:8003`) |
| `agx-orin` (`192.168.1.128`) | Surgeon tier; `Qwen2.5-32B` |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux; OpenRC, no systemd |

2. **Prepare Directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy Service** — Use Ansible playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start Service** — Enable via the appropriate init system (`systemd` on most nodes; `OpenRC` on Alpine-based `appliance-pi`).
5. **Verify Service** — Check service status and logs to confirm it is running correctly.

### Verification & Rollback

- **Health Check:** Run a health check command to verify the service is functioning.
- **Logs:** Review service logs for errors or warnings.
- **Rollback:** If issues arise, roll back the deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git Commit:** Commit changes to the `homelab-iac` repository.
- **Update Wiki:** Link the runbook in `home.md` and update the `services/` section.
- **Reindex:** Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index.

---

## Scout & Surgeon AST Code-Editing Pipeline

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) enables Raphael to safely edit multi-file codebases across the 3-tier cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 3-Tier Execution Pipeline

| Stage | Node (`IP`) | Function |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Target file slicing |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit generation |

**Stage 1 — Map (`orin-nano`):** `mapper_client.build_repo_tarball()` packages the live working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map`. The node returns a compact Markdown AST/Contract map with structured line spans.

**Stage 2 — Scout (`z170n`):** Receives the map and user task. Identifies minimal target files and line ranges. `mapper_client.slice_lines()` extracts numbered code slices (returning full files when ≤ 140 lines to preserve context).

**Stage 3 — Surgeon (`agx-orin`):** Receives the Contract Map and exact code slices. Generates verbatim `search`/`replace` hunks with a 1-shot automatic self-heal retry if a search block fails to match.

**Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`):** `verify_and_diff_edits()` copies the repo into `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching, and re-POSTs the patched tree to `orin-nano:8003/map`. Rejects patches introducing `PYTHON_SYNTAX_ERROR`. Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

**Stage 5 — Human Approval Gate:** Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Harness 4-Phase State Machine

Recent refactoring (`3b90bcc`) extracted a deterministic 4-phase state machine governing all tool execution:

1. **PLAN** — Determine which tools to invoke.
2. **VALIDATE** — Check tool safety invariants against `harness_policy.MUTATING_TOOLS`.
3. **EXECUTE** — Run the approved tool calls.
4. **UPDATE_STATE** — Persist results, close tickets, sync state.

The watchdog now implements a **2-stage stall abort** with ticket deduplication, max-seq IDs, and secret redaction (`dac8ccd`).

---

## RAG-Enhanced Lesson System

Lessons learned are persisted in `LESSONS.md` and indexed into Qdrant for retrieval-augmented generation. Recent commits ensure:

- **OtterWiki** is included in `sync_rag` and Qdrant is synced on every commit (`aafa184`).
- **Deleted document paths** are sent during incremental `sync_rag` to keep the index clean (`dfe0085`).
- `rag_search` stays inline when verified lessons match (`c3af6f0`).

---

## Future Projects

### Migrate OtterWiki

1. **Stop Container:** `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source node.
2. **Sync Data:** `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`.
3. **Update Playbooks:** Change `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`. Verify with `ansible-playbook --check --diff`.
4. **Verify & Clean Up:** Confirm `http://wiki.home` loads correctly, then decommission old host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | Ensures repeatable, safe service deployments |
| **AST** | Abstract Syntax Tree | Structural code representation used by the Map stage for contract verification |
| **RAG** | Retrieval-Augmented Generation | Lets Raphael query Qdrant for relevant lessons before answering |
| **IaC** | Infrastructure as Code | Ansible playbooks in `homelab

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:28 AM EST.*
