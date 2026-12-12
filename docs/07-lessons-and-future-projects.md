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

**Fix:** Converted inventory to standard YAML `all → children → sandbox / appliance` structure using SSH with the dedicated homelab key.

**Pattern:** Always run `ansible -i …/hosts.yml sandbox -m ping` before executing new staging playbooks.

### 2. Reserved Port `8080` on `sandbox-pi` (2026-11-30)

**Problem:** Binding a container to host port `8080` failed — an existing `python3` service already listened on `0.0.0.0:8080`. Additionally, `ansible.builtin.docker_container` is invalid (must use `community.docker.docker_container`), and Docker port mappings must follow `HOST:CONTAINER` order.

**Fix:** Switched to port `8088:80` and delegated the HTTP check to `localhost` (`ai-master`) via `delegate_to: localhost` to verify LAN reachability.

**Pattern:** Run `ss -tulpn` before assigning sandbox ports; use `community.docker.docker_container` exclusively.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** A leftover `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently overrode `hosts.yml`, causing playbooks to execute on `ai-master` (`192.168.1.102`) instead of the intended target.

**Fix:** Removed the stale `host_vars` override and installed the public key onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active.

### 4. Close Resolved Test Tickets (2026-12-10)

**Problem:** Resolved tickets in `tickets.json` were not being closed automatically.

**Fix:** Added entries with `status: "closed"` for resolved tickets. Guardrail: all resolved tickets must be explicitly marked closed to maintain accurate tracking.

### 5. Large Tool Output Spooling & Secret Redaction (2026-12-10)

**Problem:** Large tool outputs risked flooding context windows and leaking secrets into logs.

**Fix:** Implemented output spooling for oversized tool results and added secret redaction to prevent credential leakage in ticket and log data.

---

## Recent Hardening Work (Current Commits)

| Commit | Area | Summary |
|:---|:---|:---|
| `f29edaa` | Prompt / Safety | Synced `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS` |
| `dac8ccd` | Watchdog / Tickets | 2-stage stall abort, ticket dedup, max-seq IDs, secret redaction |
| `3b90bcc` | Harness | Extracted 4-phase state machine (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) |
| `dfe0085` | RAG Sync | Send deleted document paths during incremental `sync_rag` |
| `aafa184` | RAG Sync | Include OtterWiki in `sync_rag`; sync Qdrant on every commit |
| `c3af6f0` | RAG Search | Keep `rag_search` inline when verified lessons match |

---

## Future Projects

The file `future-projects.md` in `homelab-iac/docs/` remains a placeholder. No active future project entries are currently defined. This section will be populated as new initiatives are scoped.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All homelab services are provisioned declaratively via Ansible playbooks in `homelab-iac`; nothing is configured by hand. |
| **SSH** | Secure Shell | Passwordless SSH with a dedicated Ed25519 key enables automated Ansible runs across sandbox and appliance nodes. |
| **RAG** | Retrieval-Augmented Generation | `sync_rag` keeps the vector store (Qdrant) in sync with wiki content so the LLM can retrieve accurate, up-to-date context. |
| **YAML** | Yet Another Markup Language | Inventory files, playbooks, and host vars are all YAML — syntax errors or precedence mistakes (like stale `host_vars`) silently break deployments. |
| **SOP** | Standard Operating Procedure | The service bringup SOP ensures consistent, repeatable steps when adding new services to any node. |
| **DSP** | Digital Signal Processing | Great Sage DSP handles speech synthesis locally on the LAN — part of the local-first privacy architecture. |
| **VRAM** | Video RAM | Dedicated GPU memory on `z170n` enables high-speed inference for everyday queries without competing with system RAM. |
| **LAN** | Local Area Network | All services — RAG, inference, voice — run 100% locally on the LAN, never depending on cloud APIs. |
| **TLS/HTTPS** | Transport Layer Security / HTTP Secure | Tailscale provides encrypted HTTPS tunnels for remote access while keeping data local-first. |
| **Dedup** | Deduplication | Ticket deduplication prevents duplicate entries from inflating ticket counts or triggering redundant actions. |
| **State Machine** | Finite State Machine | The 4-phase harness (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) enforces disciplined, auditable tool execution with no skipped validation steps. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:28 PM EST.*
