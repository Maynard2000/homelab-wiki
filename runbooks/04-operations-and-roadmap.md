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

| Node | IP |
|---|---|
| `sandbox-pi` | `192.168.1.99` |
| `ai-master` | `192.168.1.102` |
| `z170n` | `192.168.1.103` |
| `orin-nano` | `192.168.1.116` |
| `agx-orin` | `192.168.1.128` |
| `appliance-pi` | `192.168.1.167` |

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

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) allows Raphael to safely edit multi-file codebases across the cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 5-Stage Execution Pipeline

| Stage | Node | Role |
|---|---|---|
| 1 — Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| 2 — Scout | `z170n` (`192.168.1.103:8080`) | Identify target slices |
| 3 — Surgeon | `agx-orin` (`192.168.1.128:8080`) | Generate edits |
| 4 — Verify | `ai-master` (`192.168.1.102`) | Sandbox diff check |
| 5 — Approve | `ai-master` (web UI) | Human gate |

**Key details per stage:**

- **Stage 1 (Map):** `mapper_client.build_repo_tarball()` packages the working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map`. Returns a compact Markdown AST/Contract map with structured line spans.
- **Stage 2 (Scout):** `Qwen2.5-Coder-14B` on `z170n` identifies minimal target files and line ranges. `mapper_client.slice_lines()` extracts numbered code slices (full files when ≤ 140 lines).
- **Stage 3 (Surgeon):** `Qwen2.5-32B` on `agx-orin` generates verbatim `search`/`replace` hunks with a 1-shot self-heal retry if a search block fails to match.
- **Stage 4 (Verify):** `verify_and_diff_edits()` copies the repo to `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching, re-POSTs to `orin-nano:8003/map`, and rejects any patch introducing a `PYTHON_SYNTAX_ERROR`. Writes verified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.
- **Stage 5 (Approve):** Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live files update only after explicit user approval, followed by `reload_registry()` hot-reloading.

---

## RAG-Enhanced Lesson System

Recent commits introduced a **background post-commit lesson extractor** and RAG sync pipeline:

- **`sync_rag.py`** now includes OtterWiki content and syncs to Qdrant on every commit.
- **`rag_search`** fast-paths OOM, incident, and lesson queries directly to RAG/tools via `capability_gate.py`.
- Matching `docs/LESSONS.md` entries are prepended in `rag_search` results when verified lessons match, ensuring Raphael surfaces past mistakes proactively.

---

## Future Projects

### Migrate OtterWiki

Planned migration procedure:

1. **Stop Container:** `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync Data:** `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. **Update Playbooks:** Change `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`. Verify with `--check --diff`.
4. **Verify & Clean Up:** Confirm `http://wiki.home` loads correctly, then decommission old host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters |
|---|---|---|
| **SOP** | Standard Operating Procedure | Ensures repeatable, safe service deployments |
| **AST** | Abstract Syntax Tree | Structural code representation used by Scout & Surgeon for precise edits |
| **RAG** | Retrieval-Augmented Generation | Lets Raphael query Qdrant for relevant docs/lessons before answering |
| **VRAM** | Video RAM | GPU memory budget critical for LLM inference nodes |
| **VM** | Virtual Machine | Alternative to containers for heavier isolation |
| **SSH** | Secure Shell | All Ansible and remote execution uses SSH (never `local` connection) |
| **OOM** | Out of Memory | Common failure mode; fast-pathed to RAG for instant lesson recall |
| **Qdrant** | Vector database | Stores embeddings for RAG retrieval across wiki and lessons |
| **IaC** | Infrastructure as Code | Ansible playbooks in `homelab-iac` repo define all deployments |
| **OpenRC** | Init system for Alpine | Used on `appliance-pi` instead of `systemd` |
| **rsync** | Remote Sync utility | Preserves permissions/UIDs during data migration |
| **AST Contract** | Syntax + interface map | Ensures edits don't break

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:20 PM EST.*
