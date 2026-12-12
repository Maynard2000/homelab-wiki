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

**Fix:** Converted inventory to standard YAML `all → children → sandbox / appliance` structure using SSH with the homelab ed25519 key. Always verify with `ansible -i ... sandbox -m ping` before running new playbooks.

### 2. Reserved Port 8080 on `sandbox-pi` (2026-11-30)

**Problem:** Binding container port 80 to host port 8080 failed — a `python3` service already listens on `0.0.0.0:8080`. Additionally, `ansible.builtin.docker_container` is invalid (must use `community.docker.docker_container`), and Docker port mappings must follow `HOST:CONTAINER` syntax.

**Fix:** Switched sandbox staging port to `8088:80` and delegated the HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability. Always run `ss -tulpn` before assigning sandbox ports.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** A leftover `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently overrode `hosts.yml`, causing playbooks to execute on `ai-master` (`192.168.1.102`) instead of the target node.

**Fix:** Removed the stale `host_vars` override and installed the public key onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active on both sandbox and appliance nodes.

### 4. Close Resolved Test Tickets (2026-12-10)

**Problem:** Resolved tickets in `tickets.json` were not being closed automatically.

**Fix:** Added entries with `status: "closed"` for resolved tickets. Guardrail: all resolved tickets must be explicitly marked closed to maintain accurate tracking.

### 5. Large Tool Output Spooling & Secret Redaction (2026-12-10)

**Problem:** Large tool outputs risked flooding context windows and leaking secrets in logs.

**Fix:** Implemented output spooling for oversized tool results and added secret redaction to prevent credential leakage in ticket and log data.

---

## Recent Hardening Work (Current Commits)

Recent commits reflect three major engineering thrusts:

- **4-Phase State Machine Refactor:** The harness was refactored into a clean `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` state machine, improving reliability and making each phase independently testable.
- **2-Stage Stall Abort & Ticket Dedup:** The watchdog now supports a two-stage stall abort mechanism. Ticket deduplication prevents duplicate entries, and max-sequence IDs ensure monotonic ordering. Secret redaction is applied across all ticket and log outputs.
- **RAG Sync Improvements:** `sync_rag` now includes OtterWiki as a source, syncs Qdrant on every commit, sends deleted document paths during incremental sync, and keeps `rag_search` inline when verified lessons match.

---

## Future Projects

The `future-projects.md` file in `homelab-iac/docs/` remains a placeholder. No active future project entries have been committed yet. This section will be populated as new initiatives are scoped and documented.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All homelab provisioning is declarative via Ansible playbooks in `homelab-iac` |
| **RAG** | Retrieval-Augmented Generation | `sync_rag` keeps the vector store (Qdrant) in sync with wiki and lesson content |
| **SSH** | Secure Shell | Passwordless SSH with ed25519 keys enables automated Ansible runs across nodes |
| **YAML** | YAML Ain't Markup Language | Inventory and config files use YAML; syntax errors cause silent misrouting |
| **DNS** | Domain Name System | Referenced in routing context; port and service discovery depends on correct resolution |
| **SOP** | Standard Operating Procedure | Service bringup follows a documented SOP to avoid ad-hoc mistakes |
| **VRAM** | Video RAM | GPU memory budget determines which inference models run on which nodes |
| **LAN** | Local Area Network | All services run locally; no cloud dependency for privacy and resilience |
| **DSP** | Digital Signal Processing | Great Sage DSP handles speech synthesis locally |
| **TLS/HTTPS** | Transport Layer Security / HTTP Secure | Tailscale provides encrypted HTTPS for LAN-adjacent access |
| **ARM64** | 64-bit ARM Architecture | `sandbox-pi` requires all container images to support `linux/arm64` |
| **OpenRC** | Open Runtime Community | `appliance-pi` uses OpenRC instead of systemd for service management |
| **Busybox** | Single-binary Unix utilities | `appliance-pi`'s minimal userland; limits available commands vs. full Linux distros |
| **KV-cache** | Key-Value Cache | Inference optimization; relevant to right-sized model selection per node |
| **OOM** | Out of Memory | Critical failure mode when VRAM/RAM budgets are exceeded during inference |
| **TTL** | Time to Live | DNS and cache entries expire; stale entries can cause routing failures |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:03 AM EST.*
