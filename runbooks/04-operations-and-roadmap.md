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
| **1 — Map** | `orin-nano` | `192.168.1.116:8003` | — | Packages the repo (excluding `.git`, `venv`, `__pycache__`, `*.log`) and returns a compact Markdown AST/Contract map plus structured line spans |
| **2 — Scout** | `z170n` | `192.168.1.103:8080` | `Qwen2.5-Coder-14B` | Identifies minimal target files and line ranges; `mapper_client.slice_lines()` extracts numbered code slices (full files when ≤ 140 lines) |
| **3 — Surgeon** | `agx-orin` | `192.168.1.128:8080` | `Qwen2.5-32B` | Generates verbatim `search`/`replace` hunks; includes a 1-shot automatic self-heal retry if a search block fails to match |
| **4 — Sandbox Verification** | `ai-master` → `orin-nano` | — | — | Copies repo to `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching, re-POSTs patched tree to `orin-nano:8003/map`, rejects `PYTHON_SYNTAX_ERROR` patches, writes unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` |
| **5 — Human Approval Gate** | `ai-master` | `web.py` + `static/app.js` | — | Renders unified diff in web UI with **Approve & Apply Patch** / **Discard** buttons (`POST /api/approve-patch`); live files updated only after explicit user approval, followed by automatic `reload_registry()` hot-reloading |

### Data Flow

```
lab-runner (ai-master)
  │  build_repo_tarball() → POST /map
  ▼
orin-nano:8003  ──returns──▶  AST/Contract Map + line spans
  │
  ▼
z170n:8080 (Scout)  ──returns──▶  {"slices": [{"file": "...", "start_line": N, "end_line": M}]}
  │
  ▼
agx-orin:8080 (Surgeon)  ──returns──▶  {"summary": "...", "edits": [{"file": "...", "search": "...", "replace": "..."}]}
  │
  ▼
ai-master: verify_and_diff_edits()  →  /tmp/raphael_surgery_*  →  re-POST to orin-nano:8003/map
  │  (syntax check + contract validation)
  ▼
.pending_tools/patch_*.json  →  Web UI approval  →  live repo update + reload_registry()
```

---

## Sandbox Deployment Lessons Learned

Lessons are logged in `LESSONS.md` on `ai-master`. Key rules distilled from sandbox prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`):

| Rule | Detail |
|---|---|
| **ARM64 Images Only** | `sandbox-pi` is ARM64; always verify container images support `linux/arm64` |
| **Alpine = No systemd** | `appliance-pi` runs Alpine Linux with `apk` + OpenRC (busybox userland); use `community.general.apk` and `ansible.builtin.service` |
| **SSH, Never Local** | Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99` |
| **Avoid Port 8080 on sandbox-pi** | A `python3` service already listens on `0.0.0.0:8080`; use `8088` or another free port |
| **Docker Module** | Use `community.docker.docker_container` (not `ansible.builtin.docker_container`); port mappings are `HOST:CONTAINER` |
| **host_vars Precedence** | Stale `host_vars/` files override `hosts.yml`; remove or audit them before running playbooks |
| **SSH Key** | Use `/home/maynard/.ssh/id_ed25519_homelab` for passwordless SSH to both sandbox and appliance nodes |
| **Pre-Flight Ping** | Always run `ansible -i .../hosts.yml sandbox -m ping` before executing new staging playbooks |
| **HTTP Verification** | Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability |

---

## Future Projects & Planned Migrations

### Migrate OtterWiki

A planned migration of the OtterWiki container to a new node. The runbook (`migrate-otterwiki.md`) outlines four steps:

| Step | Action | Command / Detail |
|---|---|---|
| **1** | Stop container on source | `docker-compose -f /opt/otterwiki/docker-compose.yml down` |
| **2** | Sync data with rsync | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/` |
| **3** | Update Ansible playbooks | Change `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `~/homelab-iac/playbooks/pihole.yml`; verify with `ansible-playbook --check --diff` |
| **4** | Verify and clean up | Confirm `http://wiki.home` loads pages and logins correctly; decommission old host |

---

## Wiki Planner Integration

The wiki page itself is maintained through the `_wiki_planner.py` system in `lab-runner/tools/`. This planner maps wiki slugs to source files and RAG queries:

- **Slug:** `runbooks/04-operations-and-roadmap.md`
- **Title:** "Operational Runbooks & Future Roadmap"
- **RAG Query:** `"runbook service bringup scout surgeon future projects roadmap"`
- **Source Files:** All `*.md` files under `~/homelab-iac/docs/` (discovered via `rglob`)
- **Watch Paths:** Changes to relevant directories trigger periodic review and reindexing

This ensures the wiki page stays synchronized with the canonical runbooks stored in the `homelab-iac` repository.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:28 PM EST.*
