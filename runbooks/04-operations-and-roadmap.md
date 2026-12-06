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
| **2 — Scout** | `z170n` | `192.168.1.103:8080` | `Qwen2.5-Coder-14B` | Receives the map + task, identifies minimal target files and line ranges (`{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}`); `mapper_client.slice_lines()` extracts numbered code slices (full files when ≤ 140 lines) |
| **3 — Surgeon** | `agx-orin` | `192.168.1.128:8080` | `Qwen2.5-32B` | Receives Contract Map + code slices, generates verbatim `search`/`replace` hunks (`{"summary": "...", "edits": [...]}`); includes 1-shot automatic self-heal retry if a search block fails to match |
| **4 — Sandbox Verification** | `ai-master` → `orin-nano` | — | — | `verify_and_diff_edits()` copies repo to `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching and automatic indentation alignment, re-POSTs patched tree to `orin-nano:8003/map`; rejects patches with `PYTHON_SYNTAX_ERROR` or broken HTML/JS/FastAPI contracts; writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` |
| **5 — Human Approval Gate** | `ai-master` | `web.py` + `static/app.js` | — | Renders unified diff in web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`); live files updated only after explicit user approval, followed by automatic `reload_registry()` hot-reloading |

### Data Flow Summary

```
User Task → lab-runner (ai-master)
  → POST /map to orin-nano:8003 (AST/Contract map)
  → Scout on z170n:8080 (selects slices)
  → Surgeon on agx-orin:8080 (generates edits)
  → verify_and_diff_edits() on ai-master (sandbox in /tmp)
  → Re-POST to orin-nano:8003 (syntax/contract check)
  → Unified diff → Web UI → Human Approval → Apply
```

---

## Sandbox Deployment Lessons

Lessons learned during container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`).

### Quick Reference Rules

| Node | IP | Key Constraints |
|---|---|---|
| `sandbox-pi` | `192.168.1.99` | ARM64 Raspberry Pi; always verify container images support `linux/arm64`; avoid port `8080` (occupied by `python3`) |
| `appliance-pi` | `192.168.1.167` | Alpine Linux (`apk` + OpenRC, no `systemd`, busybox userland); use `community.general.apk` and `ansible.builtin.service` |

### Key Lessons

- **Inventory syntax:** Always use standard YAML `all → children → sandbox/appliance` structure with SSH connection (`/home/maynard/.ssh/id_ed25519_homelab`). Never use `ansible_connection: local` — verify with `ansible -i ... sandbox -m ping` before running playbooks.
- **`host_vars` precedence:** Stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` can silently override `hosts.yml`, causing playbooks to execute on `ai-master` instead of the target. Remove stale overrides.
- **Docker module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings must be `HOST:CONTAINER` format.
- **Port conflicts:** Port `8080` on `sandbox-pi` is reserved by an existing `python3` service. Use `8088:80` for sandbox staging. Always run `ss -tulpn` before assigning ports.
- **HTTP verification:** Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability.

---

## Future Projects & Planned Migrations

### OtterWiki Migration

A documented procedure exists for migrating the OtterWiki instance to a new node:

| Step | Action |
|---|---|
| **1 — Stop Container** | `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source node |
| **2 — Sync Data** | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/` |
| **3 — Update Playbooks** | Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `~/homelab-iac/playbooks/pihole.yml`; verify with `ansible-playbook --check --diff` |
| **4 — Verify & Clean Up** | Confirm `http://wiki.home` loads pages and logins correctly; decommission old host |

### Wiki Planner & Auto-Regeneration

The `_wiki_planner.py` tool in `lab-runner/tools/` manages automated wiki page generation. It defines page slugs (e.g., `runbooks/04-operations-and-roadmap.md`), associated RAG queries, source file watches, and file lists. When source files change, the planner triggers regeneration and reindexing to keep the wiki current with the live codebase.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:00 UTC.*
