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

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) allows Raphael to safely edit multi-file codebases across the cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 3-Tier Execution Pipeline

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/Contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal slice ID |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit generation |
| Verify | `ai-master` → `orin-nano` | Sandbox diff |
| Approve | `web.py` UI | Human gate |

**Stage details:**

- **Stage 1 — Map:** `mapper_client.build_repo_tarball()` packages the working directory and streams it to `POST /map` on `orin-nano`. Returns compact Markdown AST/Contract map with structured line spans.
- **Stage 2 — Scout:** `z170n` (running `Qwen2.5-Coder-14B`) identifies minimal target files and line ranges. `mapper_client.slice_lines()` extracts numbered code slices.
- **Stage 3 — Surgeon:** `agx-orin` (running `Qwen2.5-32B`) generates verbatim `search`/`replace` hunks with a 1-shot automatic self-heal retry if a search block fails to match.
- **Stage 4 — Sandbox Verification:** `verify_and_diff_edits()` copies the repo to `/tmp/raphael_surgery_*`, applies edits, re-POSTs to `orin-nano:8003/map`, and rejects any patch introducing a `PYTHON_SYNTAX_ERROR`. Writes verified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.
- **Stage 5 — Human Approval Gate:** Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live files update only after explicit approval, followed by automatic `reload_registry()` hot-reloading.

---

## Autonomous Ticket Engine & Mailbox

Recent commits have added an autonomous root-cause service ticket engine and a homepage Mailbox tab. Key capabilities:

- **Ticket RCA Investigator** is grounded in the cluster profile and registered tools, enabling automated root-cause analysis.
- **Thinking tokens disabled** for JSON ticket RCA to ensure clean structured output.
- **Mailbox tab** persisted on the homepage for ticket visibility.
- **180s background hang-watchdog** wired into task heartbeats and the ticket engine to detect and recover stalled operations.
- **Verified read-only `inspect_docker` tool** added and routed to `agx-orin` for safe container inspection.

---

## Sandbox Deployment Lessons

Key lessons from container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`):

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. Avoid port `8080` (already in use). Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.
- **Inventory hygiene:** Always verify `ansible_connection` is SSH (never `local`) before running playbooks. Stale `host_vars` overrides can silently redirect execution to the wrong node.
- **SSH:** Both nodes connect over passwordless SSH using `/home/maynard/.ssh/id_ed25519_homelab`.

---

## Future Roadmap

### Migrate OtterWiki

A planned migration to move the OtterWiki container to a new target node:

1. **Stop container** on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync data** with `rsync -aHAX --numeric-ids` to the target node.
3. **Update Ansible playbooks** — change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`. Verify with `--check --diff`.
4. **Verify and clean up** — confirm `http://wiki.home` loads correctly, then decommission old host.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:55 AM EST.*
