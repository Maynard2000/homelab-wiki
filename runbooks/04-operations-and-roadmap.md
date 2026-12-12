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
4. **Start Service** — Enable via the appropriate init system (`systemd` on Debian/Ubuntu nodes, `OpenRC` on Alpine-based `appliance-pi`).
5. **Verify Service** — Check service status and logs (`journalctl -u <service>` or `rc-service <service> status`).

### Verification & Rollback

- **Health Check:** Run a health check command to verify the service is functioning.
- **Logs:** Review the service logs for any errors or warnings.
- **Rollback:** If issues are found, rollback the service deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git Commit:** Commit the changes to the `homelab-iac` repository.
- **Update Wiki:** Link the runbook in `home.md` and update the `services/` section.
- **Reindex:** Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index.

---

## Scout & Surgeon AST Code-Editing Pipeline

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) allows Raphael to safely edit multi-file codebases across the 3-tier homelab cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

### 5-Stage Execution Pipeline

| Stage | Node | What Happens |
|---|---|---|
| 1 — Map | `orin-nano` (`192.168.1.116:8003`) | Packages repo, streams to `POST /map`, returns AST/Contract map |
| 2 — Scout | `z170n` (`192.168.1.103:8080`) | Identifies minimal target files and line ranges |
| 3 — Surgeon | `agx-orin` (`192.168.1.128:8080`) | Generates verbatim search/replace hunks |
| 4 — Verify | `ai-master` → `orin-nano` | Applies edits in `/tmp`, re-maps, rejects syntax errors |
| 5 — Approve | `ai-master` (web UI) | Human reviews diff; files updated only on approval |

**Key details:**

- Stage 1 excludes `.git`, `venv`, `__pycache__`, and `*.log` from the tarball.
- Stage 2 returns full files when ≤ 140 lines to preserve surrounding block context.
- Stage 3 includes a 1-shot automatic self-heal retry if a search block fails to match.
- Stage 4 writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.
- Stage 5 triggers automatic `reload_registry()` hot-reloading after approval.

---

## Sandbox Deployment Lessons

Key lessons from `LESSONS.md` (maintained by Raphael on `ai-master`):

- **`sandbox-pi` (`192.168.1.99`):** Always verify container images support `linux/arm64`. Avoid port `8080` (already in use). Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux uses `apk` + OpenRC. Use `community.general.apk` and `ansible.builtin.service`.
- **Inventory:** Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `.99`. Stale `host_vars` files can silently override `hosts.yml`.
- **SSH:** Both sandbox and appliance nodes connect over passwordless SSH using `/home/maynard/.ssh/id_ed25519_homelab`.

---

## OtterWiki Migration Runbook

1. **Stop Container:** `docker-compose -f /opt/otterwiki/docker-compose.yml down` on the source node.
2. **Sync Data:** `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. **Update Playbooks:** Change `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `pihole.yml`. Verify with `--check --diff`.
4. **Verify & Clean Up:** Confirm `http://wiki.home` loads correctly, then decommission the old host.

---

## Future Roadmap

- **OtterWiki migration** to a dedicated node (runbook above).
- **Edge/microcontroller repositories** — Scout & Surgeon pipeline designed to extend beyond `lab-runner` and `homelab-iac`.
- **Flux-Resilient Hardware Standard** — Never hardcode mutable hardware state (RAM size, GPU model, `/dev/sd*` paths, NIC names) in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The structured representation of code that `orin-nano` maps to enable safe, surgical edits |
| **SOP** | Standard Operating Procedure | The documented checklist for safely bringing up new services |
| **RAG** | Retrieval-Augmented Generation | Lessons and wiki pages are indexed in Qdrant so Raphael can retrieve context during tasks |
| **IaC** | Infrastructure as Code | All deployments live in `~/homelab-iac` as Ansible playbooks, version-controlled in Git |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:39 PM EST.*
