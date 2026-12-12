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

**Fix:** Converted inventory to standard YAML `all → children → sandbox / appliance` structure using SSH with the homelab ed25519 key. Always verify with `ansible -i … sandbox -m ping` before running new staging playbooks.

### 2. Reserved Port 8080 on `sandbox-pi` (2026-11-30)

**Problem:** Binding a container port to host port `8080` failed with `address already in use` — an existing `python3` service already listens on `0.0.0.0:8080`. Additionally, `ansible.builtin.docker_container` is invalid (must use `community.docker.docker_container`), and Docker port mappings must follow `HOST:CONTAINER` order.

**Fix:** Switched sandbox staging port to `8088:80` and delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability. Always run `ss -tulpn` before assigning sandbox ports.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** A leftover `host_vars/sandbox-pi.yml` file with `ansible_connection: local` silently overrode `hosts.yml`, causing playbooks to execute on `ai-master` (`192.168.1.102`) instead of the target Pi.

**Fix:** Removed the stale `host_vars` override and installed the public key onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active on `sandbox-pi`.

### 4. Close Resolved Test Tickets (2026-12-10)

**Problem:** Resolved tickets in `tickets.json` were not being closed automatically.

**Fix:** Added entries for resolved tickets with a `status` of `"closed"` to ensure proper tracking. Guardrail: all resolved tickets must be explicitly marked `"closed"` in `tickets.json`.

### 5. Large Tool Output Spooling & Secret Redaction (2026-12-10)

**Problem:** Large tool outputs risked flooding context windows, and sensitive data could leak into logs.

**Fix:** Implemented output spooling for large tool results and added secret redaction to prevent credential leakage in logs and ticket data.

---

## Recent Hardening Work (Current Commits)

Recent commits reflect three major areas of improvement:

- **4-Phase State Machine Refactor (`3b90bcc`):** The harness was refactored to extract a clean 4-phase state machine: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`. This separates planning from execution, making the system more predictable and debuggable.
- **2-Stage Stall Abort & Ticket Dedup (`dac8ccd`):** The watchdog now supports a 2-stage stall abort mechanism. Ticket deduplication prevents duplicate entries, max-seq IDs ensure monotonic ordering, and secret redaction scrubs sensitive data from outputs.
- **RAG Sync Improvements (`dfe0085`, `aafa184`, `c3af6f0`):** OtterWiki was added to `sync_rag`, Qdrant is synced on every commit, deleted document paths are sent during incremental sync, and `rag_search` stays inline when verified lessons match.

---

## Future Projects

The `future-projects.md` file in `homelab-iac/docs/` remains a placeholder. No active future project entries are currently defined.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters |
|:---|:---|:---|
| IaC | Infrastructure as Code | All homelab services are provisioned declaratively via Ansible playbooks in `homelab-iac`, ensuring reproducibility and Git-tracked changes. |
| RAG | Retrieval-Augmented Generation | Lessons and documentation are synced into a vector database (Qdrant) so the AI can retrieve relevant context during inference. |
| SSH | Secure Shell | Passwordless SSH with ed25519 keys enables automated Ansible execution across all nodes. |
| YAML | YAML Ain't Markup Language | Inventory files and Ansible configs use YAML; syntax errors (like list vs. dict structure) can silently break deployments. |
| ARM64 | 64-bit ARM Architecture | `sandbox-pi` runs ARM64 — container images must explicitly support `linux/arm64` or they won't run. |
| OpenRC | Open Run Command | `appliance-pi` uses OpenRC instead of `systemd` for service management, requiring different Ansible modules. |
| DNS | Domain Name System | Referenced in node roles; Pi-hole handles DNS across the homelab. |
| LAN | Local Area Network | All services run 100% locally on the LAN, verified via delegated HTTP checks from `ai-master`. |
| VRAM | Video RAM | GPU memory on inference nodes (`z170n`, `agx-orin`) determines which models can run where. |
| DSP | Digital Signal Processing | Great Sage DSP handles speech synthesis locally for voice interactions. |
| SOP | Standard Operating Procedure | A documented service bringup SOP exists for consistently deploying new services across nodes. |
| KV-cache | Key-Value Cache | In LLM inference, caches attention keys/values to speed up token generation — relevant to VRAM budgeting. |
| OOM | Out of Memory | A critical failure mode when a process exceeds available RAM/VRAM; lessons help avoid resource misallocation. |
| TTL | Time to Live | Controls how long cached or routed data persists; relevant to DNS and service discovery configurations. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:48 AM EST.*
