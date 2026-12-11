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

**Fix:** Converted inventory to standard YAML `all → children → sandbox / appliance` structure using SSH with the homelab key. Always verify with `ansible -i ... sandbox -m ping` before running new staging playbooks.

### 2. Reserved Port 8080 on `sandbox-pi` (2026-11-30)

**Problem:** Binding a container port to host port `8080` failed with `address already in use` — an existing `python3` service already listens on `0.0.0.0:8080`. Additionally, `ansible.builtin.docker_container` is invalid (must use `community.docker.docker_container`).

**Fix:** Switched sandbox staging port to `8088:80` and delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability. Always run `ss -tulpn` before assigning sandbox ports.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** A leftover `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently overrode `hosts.yml`, causing playbooks to execute on `ai-master` (`192.168.1.102`) instead of the target Pi.

**Fix:** Removed the stale `host_vars` override and installed the public key onto `sandbox-pi` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active on `192.168.1.99`.

### 4. Close Resolved Test Tickets (2026-12-10)

**Problem:** Resolved tickets in `tickets.json` were not being closed automatically.

**Fix:** Added entries for resolved tickets with a `status` of `"closed"` to ensure proper tracking. Guardrail: all resolved tickets must be explicitly marked closed.

### 5. Large Tool Output Spooling & Secret Redaction (2026-12-10)

**Problem:** Large tool outputs risked flooding context windows and leaking secrets in logs.

**Fix:** Implemented output spooling for oversized tool responses and added secret redaction to prevent credential leakage in ticket and log data.

---

## Recent Hardening Work (Current Commits)

| Commit | Area | What Changed |
|:---|:---|:---|
| `f29edaa` | Prompt safety | Synced `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS` |
| `dac8ccd` | Watchdog & tickets | 2-stage stall abort, ticket dedup, max-seq IDs, secret redaction |
| `3b90bcc` | Harness refactor | Extracted 4-phase state machine (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) |
| `dfe0085` | RAG sync | Send deleted document paths during incremental `sync_rag` |
| `aafa184` | RAG sync | Include OtterWiki in `sync_rag` and sync Qdrant on every commit |
| `c3af6f0` | RAG search | Keep `rag_search` inline when verified lessons match |

---

## Future Projects

The file `future-projects.md` in `homelab-iac/docs/` remains a placeholder. No active future project entries are currently defined. This section will be populated as new initiatives are scoped.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All homelab provisioning is declarative via Ansible playbooks in `homelab-iac` |
| **RAG** | Retrieval-Augmented Generation | `sync_rag` keeps the vector store (Qdrant) in sync with wiki and lesson content |
| **SSH** | Secure Shell | Passwordless SSH with Ed25519 keys enables automated Ansible runs across nodes |
| **YAML** | Yet Another Markup Language | Inventory and config files use YAML; syntax errors silently break playbooks |
| **DNS** | Domain Name System | Referenced in service bringup SOP for port and routing checks |
| **SOP** | Standard Operating Procedure | `service-bringup-sop.md` defines the repeatable process for adding new services |
| **ARM64** | 64-bit ARM Architecture | `sandbox-pi` requires `linux/arm64` container images — x86 images won't run |
| **OpenRC** | Open Runtime Community | `appliance-pi` uses OpenRC instead of `systemd` for service management |
| **KV** | Key-Value | `host_vars` key-value overrides can silently change connection behavior |
| **DSP** | Digital Signal Processing | Great Sage DSP speech synthesis runs locally on the LAN |
| **VRAM** | Video Random-Access Memory | Dedicated VRAM on `z170n` handles high-speed inference workloads |
| **LAN** | Local Area Network | All services (RAG, inference, voice) run 100% locally on the LAN |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:49 PM EST.*
