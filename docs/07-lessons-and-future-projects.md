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

**Problem:** The inventory file at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` used play-level list syntax and had `ansible_connection: local`, which risked executing playbooks on `ai-master` (`192.168.1.102`) instead of SSH-ing to `sandbox-pi`.

**Fix:** Converted inventory to standard YAML `all → children → sandbox / appliance` structure using SSH with the homelab key.

**Verified pattern:** Always run `ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping` before running new staging playbooks.

---

### 2. Nginx Container Test & Reserved Port 8080 (2026-11-30)

**Problem:** Binding container port `80` to host port `8080` failed with `address already in use` on `sandbox-pi` because an existing `python3` service already listens on `0.0.0.0:8080`. Additionally, `ansible.builtin.docker_container` is invalid — the correct module is `community.docker.docker_container`.

**Fix:** Switched sandbox staging port to `8088:80` and delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability.

**Verified pattern:** Avoid port `8080` on `192.168.1.99`. Run `ss -tulpn` before assigning sandbox ports. Use `community.docker.docker_container` and verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

---

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** A leftover `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` file with `ansible_connection: local` silently overrode `hosts.yml`, causing playbooks to execute on `ai-master` instead of `sandbox-pi`.

**Fix:** Removed the stale `host_vars` override and installed the public key onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active on `192.168.1.99`.

**Verified pattern:** Both `sandbox-pi` and `appliance-pi` connect over passwordless SSH and execute Docker/Ansible tasks cleanly.

---

### 4. Close Resolved Test Tickets (2026-12-10)

**Problem:** Resolved tickets in `tickets.json` were not being closed automatically.

**Fix:** Added entries for resolved tickets with a `status` of `"closed"` to ensure proper recording.

**Guardrail:** Ensure all resolved tickets are marked `"closed"` in `tickets.json` to maintain accurate ticket status tracking.

---

### 5. Large Tool Output Spooling & Secret Redaction (2026-12-10)

**Problem:** Large tool outputs risked overflowing memory and leaking secrets in logs.

**Fix:** Implemented output spooling to disk for oversized tool results and added secret redaction to prevent credential leakage in log output.

---

### 6. 4-Phase State Machine Refactor (Recent)

**Problem:** The harness execution logic had grown ad-hoc, making it difficult to reason about tool safety and state transitions.

**Fix:** Extracted a clean 4-phase state machine: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`. This enforces that every tool call is planned, validated against safety invariants, executed, and then state is updated — in strict order.

**Recent sync:** The `TOOL SAFETY INVARIANT` prompt was synced with `harness_policy.MUTATING_TOOLS` to ensure the validation phase correctly gates destructive operations.

---

### 7. RAG Sync Improvements (Recent)

**Problem:** Incremental RAG sync was not handling deleted documents, and OtterWiki content was not indexed.

**Fix:** Deleted document paths are now sent during incremental `sync_rag`, and OtterWiki is included in `sync_rag` with Qdrant synced on every commit. When verified lessons match, `rag_search` is kept inline for faster retrieval.

---

## Future Projects

The `future-projects.md` file in `homelab-iac/docs/` remains a placeholder. No active future project entries have been committed yet. This page will be updated as new initiatives are scoped and documented.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All homelab provisioning is declarative via Ansible playbooks in `homelab-iac` |
| **RAG** | Retrieval-Augmented Generation | Lessons and docs are indexed into Qdrant for semantic search by the AI harness |
| **SSH** | Secure Shell | Passwordless SSH is the transport for all Ansible remote execution |
| **YAML** | YAML Ain't Markup Language | Inventory and config files use YAML; syntax errors silently break playbooks |
| **DNS** | Domain Name System | Referenced in service bringup SOP for node resolution |
| **SOP** | Standard Operating Procedure | Service bringup follows a documented SOP to avoid ad-hoc mistakes |
| **ARM64** | 64-bit ARM Architecture | `sandbox-pi` requires ARM64-compatible container images |
| **VRAM** | Video RAM | GPU memory budget determines which inference model runs on which node |
| **LAN** | Local Area Network | All services run locally; no cloud dependency |
| **DSP** | Digital Signal Processing | Great Sage uses DSP for speech synthesis |
| **KV-cache** | Key-Value Cache | Inference optimization for LLM token generation speed |
| **OOM** | Out of Memory | Large tool output spooling prevents OOM crashes |
| **TTL** | Time to Live | Relevant for DNS and cache expiry in service configs |
| **host_vars** | Host Variables (Ansible) | Per-host override files; stale ones can silently redirect playbook execution |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:15 AM EST.*
