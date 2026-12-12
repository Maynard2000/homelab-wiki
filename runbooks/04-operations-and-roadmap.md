# Operational Runbooks & Future Roadmap

## Overview

This page documents the standard operating procedures, operational pipelines, and planned migrations maintained by Raphael for the homelab cluster. It covers the Service Bringup SOP, the Scout & Surgeon AST code-editing pipeline, sandbox deployment lessons, the RAG-enhanced lesson system, and the OtterWiki migration runbook.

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

### Node Inventory

| Node (`IP`) | Role / Notes |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi; container prototyping |
| `ai-master` (`192.168.1.102`) | Primary orchestrator; runs `lab-runner` |
| `z170n` (`192.168.1.103`) | Scout tier; `Qwen2.5-Coder-14B` |
| `orin-nano` (`192.168.1.116`) | Map tier; AST/contract mapper (`:8003`) |
| `agx-orin` (`192.168.1.128`) | Surgeon tier; `Qwen2.5-32B` |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux; OpenRC, no systemd |

### Step-by-Step Procedure

1. **Select Node** — Pick from the inventory above based on workload requirements.
2. **Prepare Directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy Service** — Use Ansible playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start Service** — Enable via the appropriate init system (`systemd` on most nodes, `OpenRC` on `appliance-pi`).
5. **Verify Service** — Check status and logs to confirm the service is running correctly.

### Verification & Rollback

- **Health Check:** Run a health check command to verify the service is functioning.
- **Logs:** Review service logs for errors or warnings.
- **Rollback:** If issues are found, roll back the deployment and troubleshoot.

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
| **1 — Map** | `orin-nano` (`192.168.1.116:8003`) | Packages repo, streams to `POST /map`, returns AST/Contract map |
| **2 — Scout** | `z170n` (`192.168.1.103:8080`) | Identifies minimal target files and line ranges |
| **3 — Surgeon** | `agx-orin` (`192.168.1.128:8080`) | Generates verbatim search/replace hunks |
| **4 — Verify** | `ai-master` → `orin-nano` | Applies edits in `/tmp`, re-maps, rejects syntax errors |
| **5 — Approve** | `ai-master` (web UI) | Human reviews diff; files updated only on approval |

**Key details:**

- **Stage 1:** `mapper_client.build_repo_tarball()` packages the working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `orin-nano`.
- **Stage 2:** Scout identifies only the minimal slices needed. `mapper_client.slice_lines()` extracts numbered code slices (full files when ≤ 140 lines to preserve context).
- **Stage 3:** Surgeon generates `search`/`replace` hunks with a 1-shot automatic self-heal retry if a search block fails to match.
- **Stage 4:** `verify_and_diff_edits()` copies the repo to `/tmp/raphael_surgery_*`, applies edits with whitespace-tolerant span matching, and re-POSTs to `orin-nano:8003/map`. Rejects any patch introducing a `PYTHON_SYNTAX_ERROR`. Writes verified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.
- **Stage 5:** Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Sandbox Deployment Lessons

Key lessons from container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`):

- **ARM64 verification:** Always verify container images support `linux/arm64` before deploying to `sandbox-pi`.
- **Alpine Linux specifics:** `appliance-pi` uses `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.
- **Port `8080` is reserved** on `sandbox-pi` — a `python3` service already listens there. Use `8088` or another free port.
- **Docker module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings must be `HOST:CONTAINER`.
- **SSH inventory precedence:** Stale `host_vars` files can override `hosts.yml`. Always verify `ansible_connection` is `SSH` (never `local`) before running playbooks.
- **Pre-flight ping:** Always run `ansible -i <inventory> <host> -m ping` before executing new staging playbooks.

---

## OtterWiki Migration Runbook

### Steps

1. **Stop Container on Source:**
   ```bash
   docker-compose -f /opt/otterwiki/docker-compose.yml down
   ```
2. **Sync Data with rsync:**
   ```bash
   rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/
   ```
3. **Update Ansible Playbooks:** Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with:
   ```bash
   ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff
   ```
4. **Verify and Clean Up:** Confirm `http://wiki.home` loads pages and logins correctly, then clean up the old host.

---

## RAG-Enhanced Lesson System

R

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:25 AM EST.*
