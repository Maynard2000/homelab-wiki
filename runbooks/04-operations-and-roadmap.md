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
| **2 — Scout** | `z170n` | `192.168.1.103:8080` | `Qwen2.5-Coder-14B` | Receives the compact map and user task. Identifies only the minimal target files and line ranges. `mapper_client.slice_lines()` extracts numbered code slices (returning full files when ≤ 140 lines to preserve surrounding block context). |
| **3 — Surgeon** | `agx-orin` | `192.168.1.128:8080` | `Qwen2.5-32B` | Receives the Contract Map and exact code slices. Generates verbatim `search`/`replace` hunks. Includes a 1-shot automatic self-heal retry if a search block fails to match on pass 1. |
| **4 — Sandbox Verification** | `ai-master` → `orin-nano` | — | — | `verify_and_diff_edits()` copies the repo into `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching and automatic indentation alignment, re-POSTs the patched tree to `orin-nano:8003/map`. Rejects any patch introducing a `PYTHON_SYNTAX_ERROR` and reports broken HTML/JS/FastAPI contracts. Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`. |
| **5 — Human Approval Gate** | `ai-master` (web UI) | — | — | Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading. |

### Data Flow Summary

```
User Task → lab-runner (ai-master)
  → POST /map to orin-nano:8003 (AST map)
  → Scout on z170n:8080 (selects file slices)
  → Surgeon on agx-orin:8080 (generates search/replace edits)
  → Sandbox verify on ai-master (syntax + contract check)
  → Unified diff staged in .pending_tools/
  → Human approves via web UI
  → Live files updated + registry hot-reloaded
```

---

## Sandbox Deployment Lessons

Lessons learned from container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`).

### Quick Reference Rules

| Rule | Detail |
|---|---|
| **`sandbox-pi` architecture** | ARM64 Raspberry Pi — always verify container images support `linux/arm64` |
| **`appliance-pi` init system** | Alpine Linux (`apk` + OpenRC, no `systemd`, busybox userland) — use `community.general.apk` and `ansible.builtin.service` |
| **Inventory connection** | Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99` |
| **Reserved port** | Avoid port `8080` on `192.168.1.99` — an existing `python3` service already listens on `0.0.0.0:8080` |
| **Docker module** | Use `community.docker.docker_container` (not `ansible.builtin.docker_container`) |
| **Port mapping syntax** | Docker port mappings must be `HOST:CONTAINER` |
| **HTTP verification** | Check HTTP endpoints from `ai-master` via `delegate_to: localhost` |

### Key Incident Log

- **2026-11-30 — Inventory Fix:** `hosts.yml` used play-level list syntax and `ansible_connection: local`, risking local execution on `ai-master` instead of SSH to `.99`. Fixed by converting to standard YAML `all → children → sandbox / appliance` structure using SSH with `/home/maynard/.ssh/id_ed25519_homelab`.
- **2026-11-30 — Nginx Port Conflict:** Binding container port `80` to host port `8080` failed with `address already in use`. Switched sandbox staging port to `8088:80`.
- **2026-11-30 — `host_vars` Precedence:** A leftover `host_vars/sandbox-pi.yml` with `ansible_connection: local` overrode `hosts.yml` and ran playbooks on `ai-master`. Removed the stale override and installed the SSH key via `ssh-copy-id`.

---

## Future Projects & Planned Migrations

### OtterWiki Migration

A planned migration of the OtterWiki service to a new node. The runbook prescribes:

1. **Stop Container on Source** — `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync Data with rsync** — `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/`
3. **Update Ansible Playbooks** — Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `ansible-playbook --check --diff`.
4. **Verify and Clean Up** — Confirm `http://wiki.home` loads pages and logins correctly, then decommission the old host.

### Wiki Planner Integration

The `_wiki_planner.py` tool manages automated wiki page generation. The runbooks page (`runbooks/04-operations-and-roadmap.md`) is configured to watch all `*.md` files under `IAC_DIR/docs/` and uses the RAG query `"runbook service bringup scout surgeon future projects roadmap"` to pull relevant context during wiki generation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:01 PM EST.*
