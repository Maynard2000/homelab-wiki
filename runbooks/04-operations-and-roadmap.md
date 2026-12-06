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
| **5 — Human Approval Gate** | `ai-master` | `web.py` + `static/app.js` | — | Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading. |

### Data Flow Summary

```
User Task → Scout & Surgeon invocation
  → Map (orin-nano:8003) → AST/Contract Markdown
  → Scout (z170n:8080) → Minimal file slices
  → Surgeon (agx-orin:8080) → Search/Replace hunks
  → Sandbox verify (ai-master) → Syntax + contract check
  → Pending diff JSON → Web UI approval → Live apply
```

---

## Sandbox Deployment Lessons Learned

Lessons are logged in `LESSONS.md` and maintained by Raphael (`ai-master`) during container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`).

### Key Rules

| Rule | Detail |
|---|---|
| **ARM64 Verification** | `sandbox-pi` is ARM64. Always verify container images support `linux/arm64`. |
| **Alpine Init System** | `appliance-pi` runs Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`. |
| **SSH Connection** | Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`. |
| **Reserved Ports** | Avoid port `8080` on `192.168.1.99` — a `python3` service already listens there. Use `8088` for sandbox staging. |
| **Docker Module** | Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings must be `HOST:CONTAINER`. |
| **host_vars Precedence** | Stale `host_vars` files override `hosts.yml`. Remove stale overrides and verify with `ansible -i <inventory> <host> -m ping` before running playbooks. |
| **SSH Key** | Use `/home/maynard/.ssh/id_ed25519_homelab` for passwordless SSH to both sandbox and appliance nodes. |

---

## Future Projects & Planned Migrations

### OtterWiki Migration

A planned migration of the OtterWiki instance to a new node. The runbook (`migrate-otterwiki.md`) defines four steps:

| Step | Action |
|---|---|
| **1 — Stop Container** | `docker-compose -f /opt/otterwiki/docker-compose.yml down` on the source node. |
| **2 — Sync Data** | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/` to preserve UIDs and permissions. |
| **3 — Update Playbooks** | Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `ansible-playbook --check --diff`. |
| **4 — Verify & Clean Up** | Confirm `http://wiki.home` loads pages and logins correctly, then decommission the old host. |

### Wiki Planner & Watch Files

The wiki planner (`lab-runner/tools/_wiki_planner.py`) manages automated wiki page generation. The runbooks page (`runbooks/04-operations-and-roadmap.md`) is configured to watch `homelab-iac/docs/` for Markdown changes and uses the RAG query `"runbook service bringup scout surgeon future projects roadmap"` to pull relevant context. The planner tracks file dependencies via `watch` lists and pulls source files from `IAC_DIR / "docs"` when available.

---

## Quick Reference: Node Inventory & Ports

| Node | IP | Role | Key Ports |
|---|---|---|---|
| `orin-nano` | `192.168.1.116` | Map/AST service | `8003` |
| `z170n` (maynard-Z170N-Gaming-5) | `192.168.1.103` | Scout (Qwen2.5-Coder-14B) | `8080` |
| `agx-orin` | `192.168.1.128` | Surgeon (Qwen2.5-32B) | `8080` |
| `ai-master` | `192.168.1.102` | Lab runner, web UI, verification | — |
| `sandbox-pi` | `192.168.1.99` | ARM64 container staging | `8088` (avoid `8080`) |
| `appliance-pi` | `192.168.1.167` | Alpine/OpenRC appliance | — |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:15 UTC.*
