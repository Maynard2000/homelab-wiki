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

## Scout & Surgeon AST Code-Editing Workflow

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) allows Raphael to safely edit multi-file codebases (`~/lab-runner`, `~/homelab-iac`, and future edge/microcontroller repositories) with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 3-Tier Execution Pipeline

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/Contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Target file ID |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Patch generation |

**Stage details:**

- **Stage 1 — Map:** `mapper_client.build_repo_tarball()` packages the live working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map` on `orin-nano`. Returns compact Markdown AST/Contract map plus structured line spans.
- **Stage 2 — Scout:** `z170n` runs `Qwen2.5-Coder-14B`, identifies minimal target files and line ranges. `mapper_client.slice_lines()` extracts numbered code slices (full files when ≤ 140 lines).
- **Stage 3 — Surgeon:** `agx-orin` runs `Qwen2.5-32B`, generates verbatim `search`/`replace` hunks with a 1-shot automatic self-heal retry if a search block fails to match.
- **Stage 4 — Sandbox Verification:** `verify_and_diff_edits()` copies the repo to `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching, re-POSTs to `orin-nano:8003/map`, rejects patches introducing `PYTHON_SYNTAX_ERROR`, and writes verified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.
- **Stage 5 — Human Approval Gate:** Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live files update only after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Sandbox Deployment Lessons

Key rules learned from container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`):

| Node | OS / Notes |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi; verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine; `apk` + OpenRC, no `systemd` |

**Critical rules:**

- **Port `8080` is reserved** on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088` or higher for staging.
- **Docker module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings must be `HOST:CONTAINER`.
- **SSH connectivity:** Both nodes connect over passwordless SSH using `/home/maynard/.ssh/id_ed25519_homelab`. Always verify `ansible_connection` is SSH (never `local`) before running playbooks.
- **`host_vars` precedence:** Stale `host_vars` files can override `hosts.yml` settings. Remove stale overrides and verify with `ansible -i ... -m ping` before deploying.
- **HTTP verification:** Delegate HTTP checks to `localhost` (`ai-master`) via `delegate_to: localhost` to verify end-to-end LAN reachability.

---

## Future Roadmap

### Migrate OtterWiki

Planned migration of the OtterWiki container to a new target node:

1. **Stop container** on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync data** with `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/` to the target node.
3. **Update Ansible playbooks** — change `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `--check --diff`.
4. **Verify and clean up** — confirm `http://wiki.home` loads correctly, then decommission the old host.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:28 PM EST.*
