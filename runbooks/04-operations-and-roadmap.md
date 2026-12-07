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
| **4 — Sandbox Verification** | `ai-master` → `orin-nano` | — | — | `verify_and_diff_edits()` copies the repo into `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching and automatic indentation alignment, re-POSTs to `orin-nano:8003/map`. Rejects patches introducing `PYTHON_SYNTAX_ERROR`. Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`. |
| **5 — Human Approval Gate** | `ai-master` (`web.py` + `static/app.js`) | — | — | Renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading. |

### Data Flow Summary

```
User Task → lab-runner (ai-master)
  → POST /map to orin-nano:8003 (AST/Contract map)
  → Scout on z170n:8080 (selects file slices)
  → Surgeon on agx-orin:8080 (generates search/replace edits)
  → verify_and_diff_edits() on ai-master (syntax + contract validation)
  → .pending_tools/ JSON diff
  → Web UI approval gate
  → Live repo update + hot-reload
```

---

## Sandbox Deployment Lessons Learned

Lessons are logged in `LESSONS.md` and maintained by Raphael (`ai-master`) during container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`).

### Quick Reference Rules

| Node | IP | Key Constraints |
|---|---|---|
| `sandbox-pi` | `192.168.1.99` | ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. Avoid port `8080` (already in use by a `python3` service). |
| `appliance-pi` | `192.168.1.167` | Alpine Linux — uses `apk` + `OpenRC` (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`. |

### Key Lessons

- **Inventory Syntax:** Always use standard YAML `all → children → sandbox / appliance` structure with SSH connection (`/home/maynard/.ssh/id_ed25519_homelab`). Never use `ansible_connection: local` — it risks executing playbooks on `ai-master` instead of the target node.
- **`host_vars` Precedence:** Stale `host_vars/sandbox-pi.yml` files can override `hosts.yml`. Always check for and remove stale overrides.
- **Docker Module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` format.
- **Port Conflicts:** Run `ss -tulpn` before assigning sandbox ports. Port `8080` is reserved on `192.168.1.99`; use `8088` or another free port.
- **HTTP Verification:** Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability.
- **Pre-Flight Ping:** Always run `ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping` before running new staging playbooks.

---

## Future Projects & Planned Migrations

### OtterWiki Migration

A documented migration path exists for moving the OtterWiki instance to a new node:

| Step | Action |
|---|---|
| **1 — Stop Container** | `docker-compose -f /opt/otterwiki/docker-compose.yml down` on the source node |
| **2 — Sync Data** | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/` |
| **3 — Update Playbooks** | Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `ansible-playbook --check --diff`. |
| **4 — Verify & Clean Up** | Confirm `http://wiki.home` loads pages and logins correctly, then decommission the old host. |

### Wiki Planner & Page Management

The `lab-runner/tools/_wiki_planner.py` module manages wiki page generation and RAG indexing. It defines page slugs (e.g., `runbooks/04-operations-and-roadmap.md`), associated RAG queries, source file watches, and file lists. The planner watches directories like `tools/` and `docs/` for changes and triggers reindexing via `wiki_manage` with `action="reindex"` against the Qdrant vector store.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:16 AM EST.*
