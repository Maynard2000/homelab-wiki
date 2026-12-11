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

**Problem:** The inventory file at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` used play-level list syntax and had `ansible_connection: local`, which risked executing playbooks directly on `ai-master` (`192.168.1.102`) instead of SSH-ing to `sandbox-pi`.

**Fix:** Converted the inventory to standard YAML `all → children → sandbox / appliance` structure using SSH with the homelab key. Always verify with `ansible -i ... sandbox -m ping` before running new staging playbooks.

### 2. Reserved Port 8080 on `sandbox-pi` (2026-11-30)

**Problem:** Binding a container's port 80 to host port `8080` failed with `address already in use` — a `python3` service already listens on `0.0.0.0:8080`. Additionally, `ansible.builtin.docker_container` is invalid; the correct module is `community.docker.docker_container`.

**Fix:** Switched sandbox staging port to `8088:80`. HTTP checks are delegated to `localhost` (`ai-master`) via `delegate_to: localhost` to verify end-to-end LAN reachability. Always run `ss -tulpn` before assigning sandbox ports.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** A leftover `host_vars/sandbox-pi.yml` file with `ansible_connection: local` silently overrode `hosts.yml`, causing playbooks to execute on `ai-master` instead of `sandbox-pi`.

**Fix:** Removed the stale `host_vars` override and installed the public key onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active on both sandbox and appliance nodes.

### 4. Close Resolved Test Tickets (2026-12-10)

**Problem:** Resolved tickets in `tickets.json` were not being closed automatically.

**Fix:** Added entries for resolved tickets with a `status` of `"closed"` to ensure proper tracking. Guardrail: all resolved tickets must be explicitly marked `"closed"` in `tickets.json`.

### 5. Large Tool Output Spooling & Secret Redaction (2026-12-10)

**Problem:** Large tool outputs could overflow memory, and sensitive data (API keys, tokens) risked leaking into logs and ticket bodies.

**Fix:** Implemented output spooling to disk for large tool results and added secret redaction patterns to scrub credentials before writing to logs or tickets.

---

## Recent Hardening Work (Current Commits)

Recent commits reflect three major engineering thrusts:

- **4-Phase State Machine Refactor (`3b90bcc`):** The harness was refactored to extract a clean `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` state machine, improving observability and making stall detection more reliable.
- **2-Stage Stall Abort & Ticket Hardening (`dac8ccd`):** Watchdog and ticket subsystems now support a two-stage stall abort (soft warning, then hard kill), ticket deduplication to prevent duplicate entries, max-sequence IDs for monotonic ordering, and secret redaction in ticket bodies.
- **RAG Sync Improvements (`dfe0085`, `aafa184`, `c3af6f0`):** OtterWiki was added to `sync_rag`, Qdrant is synced on every commit, deleted document paths are sent during incremental sync to keep the vector store clean, and `rag_search` stays inline when verified lessons match.
- **Tool Safety Invariant (`f29edaa`):** The prompt-level tool safety invariant is now synced with `harness_policy.MUTATING_TOOLS`, ensuring the LLM's understanding of which tools mutate state stays aligned with the actual policy.

---

## Future Projects

The `future-projects.md` file in `homelab-iac/docs/` remains a placeholder. No active future project entries have been committed yet. This file is intended to capture planned expansions, new services, and architectural goals as they are defined.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All homelab services are provisioned declaratively via Ansible playbooks in `homelab-iac`; nothing is configured by hand. |
| **SSH** | Secure Shell | Passwordless SSH with a dedicated Ed25519 key is the transport for all Ansible tasks to sandbox and appliance nodes. |
| **YAML** | Yet Another Markup Language | The inventory and variable files (`hosts.yml`, `host_vars`) use YAML; syntax errors or precedence issues (like stale `host_vars`) can silently break deployments. |
| **RAG** | Retrieval-Augmented Generation | Lessons and documentation are indexed into a vector store (Qdrant) so the AI can retrieve relevant context during inference. |
| **DSP** | Digital Signal Processing | Used in Great Sage for speech synthesis; runs locally on the LAN. |
| **LAN** | Local Area Network | All services — voice, inference, RAG — run 100% locally on the LAN for privacy and resilience. |
| **SOP** | Standard Operating Procedure | A documented runbook (`service-bringup-sop.md`) defines the step-by-step process for bringing up new services. |
| **VRAM** | Video RAM | Dedicated GPU memory on `z170n` handles high-speed inference; complex planning escalates to `agx-orin`. |
| **TLS/HTTPS** | Transport Layer Security / HTTP Secure | Tailscale provides encrypted HTTPS tunnels for remote access to local services. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:31 AM EST.*
