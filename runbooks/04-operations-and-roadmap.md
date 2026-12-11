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
4. **Start Service** — Enable via the appropriate init system (`systemd` on most nodes; `OpenRC` on Alpine-based `appliance-pi`).
5. **Verify Service** — Check service status and logs (`systemctl status`, `rc-service status`, or `docker logs`).
6. **Rollback if Needed** — If issues are found, revert the deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git Commit:** Commit changes to the `homelab-iac` repository.
- **Update Wiki:** Link the runbook in `home.md` and update the `services/` section.
- **Reindex:** Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index.

---

## Scout & Surgeon AST Code-Editing Pipeline

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) allows Raphael to safely edit multi-file codebases across the 3-tier cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 5-Stage Execution Flow

| Stage | Node | Action |
|---|---|---|
| 1 — Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| 2 — Scout | `z170n` (`192.168.1.103:8080`) | Target slice ID |
| 3 — Surgeon | `agx-orin` (`192.168.1.128:8080`) | Draft edits |
| 4 — Verify | `ai-master` (`192.168.1.102`) | Sandbox diff |
| 5 — Approve | `ai-master` (web UI) | Human gate |

**Stage 1 — Map:** `mapper_client.build_repo_tarball()` packages the working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map` on `orin-nano`. Returns a compact Markdown AST/Contract map with structured line spans.

**Stage 2 — Scout:** `z170n` receives the map and task, identifies minimal target files and line ranges. `mapper_client.slice_lines()` extracts numbered code slices (full files when ≤140 lines to preserve context).

**Stage 3 — Surgeon:** `agx-orin` generates verbatim `search`/`replace` hunks with a 1-shot automatic self-heal retry if a search block fails to match.

**Stage 4 — Sandbox Verification:** `verify_and_diff_edits()` copies the repo to `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching, re-POSTs to `orin-nano:8003/map`, and rejects any patch introducing a `PYTHON_SYNTAX_ERROR`. Verified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

**Stage 5 — Human Approval Gate:** Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Files are only updated after explicit approval, followed by automatic `reload_registry()` hot-reloading.

---

## Harness 4-Phase State Machine

Recent refactoring (`3b90bcc`) extracted a deterministic 4-phase state machine governing all tool execution:

- **PLAN** — Analyze the request, select tools, build an execution plan.
- **VALIDATE** — Check tool safety invariants against `harness_policy.MUTATING_TOOLS` (commit `f29edaa`).
- **EXECUTE** — Run approved tools with 2-stage stall abort and secret redaction (commit `dac8ccd`).
- **UPDATE_STATE** — Persist results, close tickets with dedup and max-seq IDs.

---

## Sandbox Deployment Lessons

Key lessons from `LESSONS.md` (maintained during prototyping on `sandbox-pi` and `appliance-pi`):

- **ARM64 Verification:** Always verify container images support `linux/arm64` on `sandbox-pi` (`192.168.1.99`).
- **Alpine Differences:** `appliance-pi` (`192.168.1.167`) uses `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.
- **Port Conflicts:** Port `8080` is occupied on `sandbox-pi` by an existing `python3` service. Use `8088` or check `ss -tulpn` first.
- **SSH Inventory:** Always verify `ansible_connection` is SSH (never `local`) before running playbooks. Stale `host_vars` overrides can silently redirect execution to `ai-master`.
- **Docker Module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings must be `HOST:CONTAINER`.

---

## RAG-Enhanced Lesson System

The RAG (Retrieval-Augmented Generation) system keeps lessons searchable:

- `sync_rag` indexes `LESSONS.md` and OtterWiki content into Qdrant on every commit (commit `aafa184`).
- Deleted document paths are sent during incremental sync (commit `dfe0085`).
- `rag_search` runs inline when verified lessons match (commit `c3af6f0`).

---

## Future Projects: OtterWiki Migration

The runbook for migrating OtterWiki to a new node:

1. **Stop Container** — `docker-compose

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:01 PM EST.*
