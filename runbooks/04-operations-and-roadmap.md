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

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) allows Raphael to safely edit multi-file codebases (`~/lab-runner`, `~/homelab-iac`, and future edge/microcontroller repositories) across the 3-tier homelab cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 3-Tier Execution Pipeline

| Stage | Node | Role |
|---|---|---|
| **Map** | `orin-nano` (`192.168.1.116:8003`) | AST/Contract map |
| **Scout** | `z170n` (`192.168.1.103:8080`) | Target file ID |
| **Surgeon** | `agx-orin` (`192.168.1.128:8080`) | Edit generation |

- **Stage 1 — Map:** `mapper_client.build_repo_tarball()` packages the live working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map`. `orin-nano` returns the compact Markdown AST/Contract map plus structured line spans.
- **Stage 2 — Scout:** `z170n` runs `Qwen2.5-Coder-14B`. It identifies only the minimal target files and line ranges. `mapper_client.slice_lines()` extracts numbered code slices (returning full files when ≤ 140 lines to preserve surrounding block context).
- **Stage 3 — Surgeon:** `agx-orin` runs `Qwen2.5-32B`. It generates verbatim `search`/`replace` hunks with a 1-shot automatic self-heal retry if a search block fails to match on pass 1.
- **Stage 4 — Sandbox Verification & Staging:** `verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using whitespace-tolerant span matching and automatic indentation alignment, and re-POSTs the patched tree to `orin-nano:8003/map`. Rejects any patch that introduces a `PYTHON_SYNTAX_ERROR`. Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.
- **Stage 5 — Human Approval Gate:** Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Sandbox Deployment Lessons

Key lessons from container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`):

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux (`apk` + OpenRC, no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.
- **Port `8080` is reserved** on `sandbox-pi` — an existing `python3` service listens on `0.0.0.0:8080`. Use `8088` or another free port.
- **Docker module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings must be `HOST:CONTAINER`.
- **SSH connectivity:** Both `sandbox-pi` and `appliance-pi` connect over passwordless SSH using `/home/maynard/.ssh/id_ed25519_homelab`. Always verify `ansible_connection` is SSH (never `local`) before running playbooks.
- **`host_vars` precedence:** Stale `host_vars` files can override `hosts.yml` settings. Remove stale overrides when changing connection methods.

---

## Future Roadmap

### Migrate OtterWiki

A planned migration of the OtterWiki container to a new target node:

1. **Stop Container on Source** — `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync Data** — `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/`
3. **Update Ansible Playbooks** — Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `ansible-playbook --check --diff`.
4. **Verify and Clean Up** — Confirm `http://wiki.home` loads pages and logins correctly, then decommission the old host.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:29 PM EST.*
