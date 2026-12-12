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

**Problem:** Binding a container to host port `8080` failed with `address already in use` — an existing `python3` service already listens on `0.0.0.0:8080`.

**Fix:** Switched sandbox staging port to `8088:80`. Also corrected `ansible.builtin.docker_container` (invalid) to `community.docker.docker_container`, and verified HTTP endpoints from `ai-master` via `delegate_to: localhost`. Always run `ss -tulpn` before assigning sandbox ports.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** A leftover `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently overrode `hosts.yml`, causing playbooks to execute on `ai-master` (`192.168.1.102`) instead of `sandbox-pi`.

**Fix:** Removed the stale `host_vars` override and installed the public key onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active on both sandbox and appliance nodes.

### 4. Close Resolved Test Tickets (2026-12-10)

**Problem:** Resolved tickets in `tickets.json` were not being closed automatically.

**Fix:** Added entries with `status: "closed"` for resolved tickets. Guardrail: ensure all resolved tickets are explicitly marked closed to maintain accurate tracking.

### 5. Large Tool Output Spooling & Secret Redaction (2026-12-10)

**Problem:** Large tool outputs risked flooding context windows and leaking secrets in logs.

**Fix:** Implemented output spooling for oversized tool results and added secret redaction to prevent credential leakage in ticket and log data.

---

## Recent Hardening Work (Current Commits)

| Commit | Area | What Changed |
|:---|:---|:---|
| `f29edaa` | Prompt safety | Synced `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS` |
| `dac8ccd` | Watchdog & tickets | 2-stage stall abort, ticket dedup, max-seq IDs, secret redaction |
| `3b90bcc` | Harness | Extracted 4-phase state machine (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) |
| `dfe0085` | RAG sync | Send deleted document paths during incremental `sync_rag` |
| `aafa184` | RAG sync | Include OtterWiki in `sync_rag` and sync Qdrant on every commit |
| `c3af6f0` | RAG search | Keep `rag_search` inline when verified lessons match |

---

## Future Projects

The file `future-projects.md` in `homelab-iac/docs/` is currently a placeholder. No active future project entries have been committed yet. This section will be populated as new initiatives are scoped.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All homelab services are provisioned declaratively via Ansible playbooks in `homelab-iac`, ensuring reproducibility and Git-tracked changes. |
| **SSH** | Secure Shell | Passwordless SSH with `id_ed25519_homelab` is the backbone for all remote Ansible execution to sandbox and appliance nodes. |
| **RAG** | Retrieval-Augmented Generation | `sync_rag` keeps the vector database (Qdrant) in sync with OtterWiki and lesson files so the AI can retrieve accurate, up-to-date context. |
| **YAML** | Yet Another Markup Language | The inventory and configuration files (`hosts.yml`, `host_vars/`) use YAML; syntax errors or precedence issues caused real deployment failures. |
| **DNS** | Domain Name System | Referenced in the truncated inventory lesson (`ansi…` likely `ansible_connection`), DNS and connection settings must be correct for remote node targeting. |
| **SOP** | Standard Operating Procedure | The `service-bringup-sop.md` runbook codifies the step-by-step process for adding new services, preventing ad-hoc mistakes. |
| **VRAM** | Video RAM | GPU memory on nodes like `z170n` and `agx-orin` determines which inference models can run where. |
| **LAN** | Local Area Network | All services (voice, RAG, LLM inference) run locally on the LAN for privacy and resilience. |
| **DSP** | Digital Signal Processing | Great Sage DSP handles speech synthesis locally, part of the voice pipeline. |
| **ARM64** | 64-bit ARM Architecture | `sandbox-pi` runs ARM64; container images must explicitly support `linux/arm64` or they won't run. |
| **OpenRC** | Open Runtime Community | The init system on `appliance-pi` (Alpine Linux) — replaces `systemd` and requires different service management commands. |
| **KV-cache** | Key-Value Cache | In LLM inference, caching key-value attention pairs speeds up token generation; relevant to the right-sized inference strategy across nodes. |
| **OOM** | Out of Memory | A critical failure mode when VRAM or RAM is exhausted; the memory/VRAM budget check in the SOP prevents this. |
| **TTL** | Time to Live | DNS TTL values and

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:19 PM EST.*
