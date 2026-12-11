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
5. **Verify Service** — Check status and logs.

### Verification & Rollback

- **Health Check:** Run a health check to confirm the service is functioning.
- **Logs:** Review service logs for errors or warnings.
- **Rollback:** If issues are found, rollback the service deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git Commit:** Commit changes to the `homelab-iac` repository.
- **Update Wiki:** Link the runbook in `home.md` and update the `services/` section.
- **Reindex:** Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index.

---

## Scout & Surgeon AST Code-Editing Pipeline

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) allows Raphael to safely edit multi-file codebases across the 3-tier cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 5-Stage Execution Pipeline

| Stage | Node | What Happens |
|---|---|---|
| 1 — Map | `orin-nano` (`192.168.1.116:8003`) | Packages repo, streams to `POST /map`, returns AST/contract map |
| 2 — Scout | `z170n` (`192.168.1.103:8080`) | Identifies minimal target files and line ranges |
| 3 — Surgeon | `agx-orin` (`192.168.1.128:8080`) | Generates verbatim search/replace hunks |
| 4 — Verify | `ai-master` → `orin-nano` | Applies edits in `/tmp`, re-maps, rejects syntax errors |
| 5 — Approve | `ai-master` (web UI) | Human reviews diff; files updated only after approval |

**Key details:**

- Stage 2 uses `Qwen2.5-Coder-14B` on `z170n` to identify minimal slices. Files ≤ 140 lines are returned in full to preserve context.
- Stage 3 uses `Qwen2.5-32B` on `agx-orin` with a 1-shot automatic self-heal retry if a search block fails to match.
- Stage 4 writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.
- Stage 5 renders the diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`), followed by automatic `reload_registry()` hot-reloading.

---

## Sandbox Deployment Lessons

Key lessons from container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`):

- **ARM64 images only** on `sandbox-pi` — always verify container images support `linux/arm64`.
- **Avoid port `8080`** on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088` or higher.
- **`appliance-pi` runs Alpine** — use `community.general.apk` and `ansible.builtin.service` (OpenRC, not systemd).
- **SSH inventory precedence** — stale `host_vars` files can override `hosts.yml`; always audit both before running playbooks.
- **Docker module** — use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- **Ticket hygiene** — resolved tickets must be marked `"closed"` in `tickets.json` for accurate tracking.

---

## RAG-Enhanced Lesson System

Raphael maintains a persistent engineering log (`LESSONS.md`) that feeds into the Qdrant RAG index. Recent commits show:

- **Incremental sync** now sends deleted document paths during `sync_rag` to keep the index clean.
- **OtterWiki** is included in `sync_rag` and Qdrant is synced on every commit.
- **Inline `rag_search`** is kept when verified lessons match, reducing redundant lookups.

---

## Future Projects & Planned Migrations

### Migrate OtterWiki

A documented runbook exists for migrating OtterWiki between nodes:

1. Stop the container on the source node (`docker-compose down`).
2. Sync data with `rsync -aHAX --numeric-ids` to the target node.
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `pihole.yml`.
4. Verify with `--check --diff`, then apply playbooks and confirm `http://wiki.home` loads correctly.

### Flux-Resilient Hardware Standard

A standing rule: never hardcode mutable hardware state (RAM size, DIMMs, GPU model, `/dev/sd*` paths, NIC names) in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | The Service Bringup SOP ensures repeatable, safe deployments across all nodes |
| **AST** | Abstract Syntax Tree | The Scout & Surge

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:58 PM EST.*
