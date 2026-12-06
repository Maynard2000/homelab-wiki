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
| **1 — Map** | `orin-nano` | `192.168.1.116:8003` | — | Packages the repo (excluding `.git`, `venv`, `__pycache__`, `*.log`) and returns a compact Markdown AST/Contract map with structured line spans |
| **2 — Scout** | `z170n` | `192.168.1.103:8080` | `Qwen2.5-Coder-14B` | Identifies minimal target files and line ranges from the map |
| **3 — Surgeon** | `agx-orin` | `192.168.1.128:8080` | `Qwen2.5-32B` | Generates verbatim search/replace edit hunks with a 1-shot self-heal retry on match failure |
| **4 — Sandbox Verification** | `ai-master` → `orin-nano` | — | — | Copies repo to `/tmp/raphael_surgery_*`, applies edits, re-POSTs to `orin-nano:8003/map`, rejects `PYTHON_SYNTAX_ERROR` patches, writes verified diffs to `~/lab-runner/.pending_tools/` |
| **5 — Human Approval Gate** | `web.py` + `static/app.js` | — | — | Renders unified diff in the web UI with **Approve & Apply Patch** / **Discard** buttons; live files update only after explicit approval, followed by `reload_registry()` hot-reload |

### Data Flow

1. `mapper_client.build_repo_tarball()` streams the working directory to `POST /map` on `orin-nano`.
2. The Scout receives the map and returns `{"slices": [{"file": "...", "start_line": N, "end_line": M}]}`.
3. `mapper_client.slice_lines()` extracts numbered code slices (full files when ≤ 140 lines for context).
4. The Surgeon produces `{"summary": "...", "edits": [{"file": "path.py", "search": "old", "replace": "new"}]}`.
5. `verify_and_diff_edits()` applies whitespace-tolerant span matching with automatic indentation alignment, validates syntax, and stages the patch.

---

## Sandbox Deployment Lessons Learned

Key lessons from `LESSONS.md`, maintained during container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`).

### Quick Reference Rules

| Rule | Detail |
|---|---|
| **`sandbox-pi` (`192.168.1.99`)** | ARM64 Raspberry Pi — always verify container images support `linux/arm64` |
| **`appliance-pi` (`192.168.1.167`)** | Alpine Linux (`apk` + OpenRC, no `systemd`, busybox userland) — use `community.general.apk` and `ansible.builtin.service` |
| **Inventory** | Always verify `ansible_connection` is SSH (never `local`) before running playbooks |

### Key Lessons

- **Reserved Port `8080` on `sandbox-pi`:** A `python3` service already listens on `0.0.0.0:8080`. Use port `8088` for sandbox staging instead. Always run `ss -tulpn` before assigning ports.
- **Docker Module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings must be `HOST:CONTAINER`.
- **`host_vars` Precedence:** A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently overrode `hosts.yml`, causing playbooks to run on `ai-master` instead of the target. Remove stale overrides.
- **SSH Key Setup:** Both `sandbox-pi` and `appliance-pi` connect over passwordless SSH using `/home/maynard/.ssh/id_ed25519_homelab`. Verify with `ansible -i ... sandbox -m ping` before running new playbooks.
- **HTTP Verification:** Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability.

---

## Future Roadmap

### Migrate OtterWiki

A planned migration of the OtterWiki service to a new target node:

1. **Stop Container on Source:** `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync Data:** `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/`
3. **Update Ansible Playbooks:** Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `ansible-playbook --check --diff`.
4. **Verify and Clean Up:** Confirm `http://wiki.home` loads correctly, then decommission the old host.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:30 UTC.*
