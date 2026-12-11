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

**Problem:** The inventory file at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` used play-level list syntax and `ansible_connection: local`, which risked executing playbooks locally on `ai-master` instead of SSH-ing to `sandbox-pi`.

**Fix:** Converted the inventory to standard YAML `all → children → sandbox / appliance` structure using SSH with the ed25519 key. Always verify with `ansible -i … sandbox -m ping` before running new staging playbooks.

### 2. Nginx Container Test & Reserved Port 8080 (2026-11-30)

**Problem:** Binding container port `80` to host port `8080` on `sandbox-pi` failed with `address already in use` — an existing `python3` service already listens on `0.0.0.0:8080`. Additionally, `ansible.builtin.docker_container` is invalid (must use `community.docker.docker_container`), and Docker port mappings must follow `HOST:CONTAINER` order.

**Fix:** Switched sandbox staging port to `8088:80` and delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability. Always run `ss -tulpn` before assigning sandbox ports.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** A leftover `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` file with `ansible_connection: local` silently overrode `hosts.yml`, causing playbooks to run on `ai-master` (`192.168.1.102`) instead of the target node.

**Fix:** Removed the stale `host_vars` override and installed the public key onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active on `sandbox-pi`.

### 4. Close Resolved Test Tickets (2026-12-10)

**Problem:** Resolved tickets in `tickets.json` were not being closed automatically, leaving stale entries.

**Fix:** Added entries for resolved tickets with a `status` of `"closed"` to ensure accurate ticket lifecycle tracking. Guardrail: all resolved tickets must be explicitly marked `"closed"` in `tickets.json`.

### 5. Large Tool Output Spooling & Secret Redaction (2026-12-10)

**Problem:** Large tool outputs could overflow memory, and sensitive data (API keys, tokens) risked leaking into logs and ticket bodies.

**Fix:** Implemented output spooling to disk for oversized tool results and added secret redaction patterns that scrub credentials before writing to `tickets.json` or log files.

---

## Recent Hardening Work (Current Sprint)

Recent commits reflect three major improvements to the `lab-runner` harness:

- **4-Phase State Machine** (`3b90bcc`): The harness now follows a strict `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` cycle, extracted into discrete phases for clarity and testability.
- **2-Stage Stall Abort & Ticket Dedup** (`dac8ccd`): Watchdog and ticket subsystems now support a two-stage stall abort (warning then kill), ticket deduplication to prevent duplicate entries, max-sequence IDs for ordering, and secret redaction in all outputs.
- **Tool Safety Invariant Sync** (`f29edaa`): The prompt-level tool safety rules are now synchronized with `harness_policy.MUTATING_TOOLS`, ensuring the LLM's instructions match the actual set of tools that can mutate state.
- **RAG Sync Improvements** (`dfe0085`, `aafa184`, `c3af6f0`): `sync_rag` now sends deleted document paths during incremental sync, includes OtterWiki in the sync scope, syncs Qdrant on every commit, and keeps `rag_search` inline when verified lessons match.

---

## Future Projects

The `future-projects.md` file in `homelab-iac/docs/` remains a placeholder. No projects have been formally scoped yet. This section will be populated as new initiatives are planned and prioritized.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All homelab services are provisioned declaratively via Ansible playbooks in `homelab-iac`, ensuring reproducibility and Git-tracked changes. |
| **SSH** | Secure Shell | The protocol used for passwordless remote execution from `ai-master` to `sandbox-pi` and `appliance-pi` using ed25519 keys. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventory files (`hosts.yml`, `host_vars`); syntax errors or precedence issues here caused multiple lessons. |
| **RAG** | Retrieval-Augmented Generation | The system that syncs documents (including OtterWiki) into Qdrant for semantic search, keeping LLM responses grounded in homelab knowledge. |
| **DNS** | Domain Name System | Referenced in service bringup SOPs; port and service conflicts (like port 8080) often manifest as DNS or routing issues. |
| **SOP** | Standard Operating Procedure | The documented step-by-step process for bringing up new services, ensuring consistency across nodes. |
| **VRAM** | Video RAM | Dedicated GPU memory on nodes like `z170n` and `agx-orin` that determines which inference models can run where. |
| **LAN** | Local Area Network | The homelab operates 100% locally on the LAN (and over Tailscale HTTPS), prioritizing privacy and resilience. |
| **DSP** | Digital Signal Processing | Great Sage DSP speech synthesis runs locally as part of the voice pipeline. |
| **KV-cache** | Key-Value Cache | In LLM inference, the cached attention keys/values that consume VRAM; relevant when sizing models for specific nodes. |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:03 PM EST.*
