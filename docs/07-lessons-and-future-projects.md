# Lessons Learned & Future Roadmap

## Overview

This page documents engineering lessons captured during homelab container prototyping and deployment, along with the current state of future project planning. The lessons are maintained in `LESSONS.md` within the `homelab-iac` repository and serve as a persistent engineering log authored by Raphael on `ai-master`. The future projects file (`future-projects.md`) remains a placeholder awaiting content.

Recent commits show active hardening work: a 4-phase state machine refactor (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`), 2-stage stall abort with ticket deduplication and secret redaction, and RAG sync improvements including OtterWiki integration and deleted document path handling during incremental sync.

---

## Sandbox & Appliance Nodes

Two dedicated nodes form the testing and deployment pipeline for containerized services:

| Node | OS / Environment | Role |
|:---|:---|:---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Container prototyping and staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux (OpenRC, busybox) | Production-style appliance deployment |

**Key constraints:**

- `sandbox-pi` is ARM64 — every container image must support `linux/arm64`.
- `appliance-pi` runs Alpine Linux with `apk` and OpenRC — there is no `systemd`, and the userland is busybox-based. Ansible tasks targeting `appliance-pi` must use `community.general.apk` for package management and `ansible.builtin.service` for service control.
- Both nodes connect over passwordless SSH using the key `/home/maynard/.ssh/id_ed25519_homelab`.

---

## Lessons Learned Log

### 1. Inventory Connection Syntax (2026-11-30)

**Problem:** The inventory file at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` used play-level list syntax and `ansible_connection: local`, risking local execution on `ai-master` instead of SSH to `sandbox-pi`.

**Fix:** Converted inventory to standard YAML `all → children → sandbox / appliance` structure using SSH with the homelab key. Always verify with `ansible -i … sandbox -m ping` before running new staging playbooks.

### 2. Reserved Port 8080 on `sandbox-pi` (2026-11-30)

**Problem:** Binding a container port to host port `8080` failed with `address already in use` because an existing `python3` service already listens on `0.0.0.0:8080`. Additionally, `ansible.builtin.docker_container` is invalid — the correct module is `community.docker.docker_container`.

**Fix:** Switched sandbox staging port to `8088:80` and delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability. Always run `ss -tulpn` before assigning sandbox ports.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** A leftover `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently overrode `hosts.yml`, causing playbooks to execute on `ai-master` (`192.168.1.102`) instead of the target node.

**Fix:** Removed the stale `host_vars` override and installed the public key onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active on `sandbox-pi`.

### 4. Close Resolved Test Tickets (2026-12-10)

**Problem:** Resolved tickets in `tickets.json` were not being closed automatically.

**Fix:** Added entries for resolved tickets with a `status` of `"closed"` to ensure proper recording. Guardrail: all resolved tickets must be marked `"closed"` in `tickets.json`.

### 5. Large Tool Output Spooling & Secret Redaction (2026-12-10)

**Problem:** Large tool outputs risked flooding context windows and leaking secrets in logs.

**Fix:** Implemented output spooling for oversized tool responses and added secret redaction to prevent credential leakage in ticket and log data.

---

## Recent Hardening Work (Current Commits)

Recent commits reflect three major engineering threads:

- **4-Phase State Machine Refactor** (`3b90bcc`): The harness was refactored to extract a clean `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` state machine, improving reliability and debuggability of automated workflows.
- **2-Stage Stall Abort & Ticket Dedup** (`dac8ccd`): Watchdog and ticketing subsystems now support a two-stage stall abort mechanism, ticket deduplication, max-sequence IDs, and secret redaction for safer automated operations.
- **RAG Sync Improvements** (`aafa184`, `dfe0085`, `c3af6f0`): OtterWiki was added to `sync_rag`, Qdrant is synced on every commit, deleted document paths are sent during incremental sync, and `rag_search` is kept inline when verified lessons match.
- **Tool Safety Invariant** (`f29edaa`): The prompt-level tool safety invariant was synced with `harness_policy.MUTATING_TOOLS` to ensure consistent guardrails.

---

## Future Projects

The `future-projects.md` file in `homelab-iac/docs/` remains a placeholder. No active future project entries have been committed yet. This section will be populated as new initiatives are scoped and documented.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All homelab services are provisioned declaratively via Ansible playbooks in `homelab-iac`, ensuring reproducibility and Git-tracked changes. |
| **RAG** | Retrieval-Augmented Generation | Lessons and documentation are synced to a vector database (Qdrant) so the AI can retrieve relevant context during task execution. |
| **SSH** | Secure Shell | Passwordless SSH with dedicated keys (`id_ed25519_homelab`) enables automated Ansible playbooks across nodes without interactive login. |
| **YAML** | YAML Ain't Markup Language | The format used for Ansible inventory files (`hosts.yml`, `host_vars`); syntax errors here silently break deployment targets. |
| **DNS** | Domain Name System | Referenced in service bringup SOPs; port and hostname resolution must be verified before deploying new services. |
| **SOP** | Standard Operating Procedure | The `service-bringup-sop.md` runbook defines the repeatable checklist for safely adding new services to the cluster. |
| **ARM64** | 64-bit ARM Architecture | `sandbox-pi` runs on ARM64, so every container image must have a `linux/arm64` build — a common source of deployment failures. |
| **DSP** | Digital Signal Processing | Used in the homelab's speech synthesis pipeline (Great Sage DSP); relevant to voice-enabled services. |
| **VRAM** | Video RAM | Dedicated GPU memory on nodes like `z170n` and `agx-orin` determines which inference models can run where. |
| **LAN** | Local Area Network | All services run locally on the LAN (and over Tailscale HTTPS) for privacy and resilience — no cloud dependencies. |
| **KV-cache** | Key-Value Cache | In LLM inference, caching key-value attention states speeds up repeated token generation; relevant to inference node tuning. |
| **OOM** | Out of Memory | A critical failure mode when a process exceeds available RAM; spooling large tool outputs (Lesson 5) helps prevent OOM conditions. |
| **TTL** | Time to Live | A value

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:38 PM EST.*
