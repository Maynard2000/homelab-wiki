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

1. **Select Node** — Pick from the inventory: `pihole`, `maynard-ThinkPad-P53`, `sandbox`, `ai-master`, `maynard-Z170N-Gaming-5`, `agx-orin`, `appliance`, `worker-01`.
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

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) enables safe multi-file code edits across the cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 5-Stage Execution Pipeline

| Stage | Node | Role |
|---|---|---|
| **1 — Map** | `orin-nano` (`192.168.1.116:8003`) | Packages repo, returns AST/Contract map |
| **2 — Scout** | `z170n` (`192.168.1.103:8080`) | Identifies minimal target files & line ranges |
| **3 — Surgeon** | `agx-orin` (`192.168.1.128:8080`) | Generates search/replace hunks |
| **4 — Verify** | `ai-master` → `orin-nano` | Applies edits in `/tmp`, re-checks syntax |
| **5 — Approve** | `web.py` UI | Human gate before live file update |

**Key details:**

- **Stage 1:** `mapper_client.build_repo_tarball()` streams the working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) to `POST /map`.
- **Stage 2:** Scout model (`Qwen2.5-Coder-14B`) returns `{"slices": [...]}`. Files ≤140 lines are returned in full for context.
- **Stage 3:** Surgeon model (`Qwen2.5-32B`) produces verbatim `search`/`replace` hunks with a 1-shot self-heal retry on match failure.
- **Stage 4:** `verify_and_diff_edits()` copies the repo to `/tmp/raphael_surgery_*`, applies whitespace-tolerant span matching, rejects `PYTHON_SYNTAX_ERROR`, and writes diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.
- **Stage 5:** Raphael renders the diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live files update only after explicit approval, followed by automatic `reload_registry()` hot-reloading.

---

## Sandbox Deployment Lessons

Key rules from `LESSONS.md` for `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`):

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux (`apk` + OpenRC, no `systemd`). Use `community.general.apk` and `ansible.builtin.service`.
- **Port `8080` is reserved** on `sandbox-pi` — use `8088` or higher for staging containers.
- **Inventory:** Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`.
- **SSH key:** `/home/maynard/.ssh/id_ed25519_homelab` is used for passwordless access to both nodes.
- **Docker module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- **Verification:** Delegate HTTP checks to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm LAN reachability.

---

## Future Roadmap

### Migrate OtterWiki

Planned migration of the OtterWiki container to a new target node:

1. **Stop container** on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync data** with `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/` to target.
3. **Update Ansible playbooks** — change `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`. Verify with `--check --diff`.
4. **Verify** `http://wiki.home` loads correctly, then clean up old host.

### Recent Infrastructure Changes

- **`reset_sandbox` tool** added to mutating_tools confirmation gate — uses `homelab-iac` `inventory.ini` and verifies boot timestamp change after immutable overlayroot reset.
- **`worker-01`** renamed from `pi4-worker-01` across telemetry metadata, triage, and inventory.
- **180s background hang-watchdog** wired into task heartbeats and ticket engine.
- **`create_tool` hardened** with fence/think stripping and syntax retry logic.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:35 AM EST.*
