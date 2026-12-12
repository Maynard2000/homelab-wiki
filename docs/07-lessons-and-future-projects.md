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

**Fix:** Converted inventory to standard YAML `all → children → sandbox / appliance` structure using SSH with `/home/maynard/.ssh/id_ed25519_homelab`.

**Verified pattern:** Always run `ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping` before running new staging playbooks.

---

### 2. Nginx Container Test & Reserved Port 8080 (2026-11-30)

**Problem:** Binding container port `80` to host port `8080` failed with `address already in use` on `sandbox-pi` because an existing `python3` service already listens on `0.0.0.0:8080`. Also, `ansible.builtin.docker_container` is invalid (must use `community.docker.docker_container`), and Docker port mappings must be `HOST:CONTAINER`.

**Fix:** Switched sandbox staging port to `8088:80` and delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability.

**Verified pattern:** Avoid port `8080` on `192.168.1.99`, use `community.docker.docker_container`, check `ss -tulpn` before assigning sandbox ports, and verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

---

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** A leftover `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` file with `ansible_connection: local` overrode `hosts.yml` and ran playbooks on `ai-master` (`192.168.1.102`) instead of the sandbox.

**Fix:** Removed the stale `host_vars` override and installed `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active on `192.168.1.99`.

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly.

---

### 4. Close Resolved Test Tickets (2026-12-10)

**Problem:** Resolved tickets were not being closed automatically in `tickets.json`.

**Fix:** Added entries for resolved tickets with a `status` of `"closed"` to ensure they are properly recorded and managed.

**Guardrail:** Ensure all resolved tickets are marked as `"closed"` in `tickets.json` to maintain accurate ticket status tracking.

---

### 5. Large Tool Output Spooling & Secret Redaction (2026-12-10)

**Problem:** Large tool outputs risked flooding context windows, and sensitive data could leak into logs.

**Fix:** Implemented output spooling for large tool results and added secret redaction to prevent credential leakage in logs and ticket entries.

---

## Recent Hardening Work (Current Commits)

Recent commits reflect ongoing improvements to the automation harness:

- **4-Phase State Machine** (`3b90bcc`): Refactored the harness into `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, making tool execution more predictable and auditable.
- **2-Stage Stall Abort & Ticket Dedup** (`dac8ccd`): Watchdog now aborts stalled operations in two stages, ticket IDs use max-sequence numbering to avoid collisions, and secrets are redacted from all outputs.
- **Tool Safety Invariant Sync** (`f29edaa`): The prompt-level tool safety rules are now synchronized with `harness_policy.MUTATING_TOOLS`, ensuring the LLM never invokes destructive tools without validation.
- **RAG Sync Improvements** (`dfe0085`, `aafa184`, `c3af6f0`): OtterWiki is included in `sync_rag`, Qdrant is synced on every commit, deleted document paths are sent during incremental sync, and `rag_search` stays inline when verified lessons match.

---

## Future Projects

The `future-projects.md` file in `homelab-iac/docs/` remains a placeholder. No active future project entries are currently defined. This file will be populated as new initiatives are scoped.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All homelab services are provisioned declaratively via Ansible playbooks in `homelab-iac`, ensuring reproducibility and Git-tracked changes. |
| **SSH** | Secure Shell | Passwordless SSH with Ed25519 keys enables automated Ansible execution across sandbox and appliance nodes. |
| **RAG** | Retrieval-Augmented Generation | Lessons and documentation are synced to Qdrant for semantic search, letting the AI retrieve relevant context during tasks. |
| **YAML** | Yet Another Markup Language | The configuration format for Ansible inventories, playbooks, and variables — syntax errors here cause silent misrouting. |
| **DNS** | Domain Name System | Referenced in service bringup SOPs for node resolution across the LAN. |
| **SOP** | Standard Operating Procedure | The service bringup SOP defines a repeatable checklist for deploying new services on any homelab node. |
| **VRAM** | Video RAM | Dedicated GPU memory on nodes like `z170n` enables high-speed inference for everyday queries. |
| **LAN** | Local Area Network | All services run locally on the LAN and over Tailscale HTTPS

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:18 AM EST.*
