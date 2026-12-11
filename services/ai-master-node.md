# AI Master Node — Deep Dive

## Overview

The **AI Master Node** (`ai-master`) is the control plane and Raphael runner host in the homelab cluster. It serves as the orchestration brain — running Ansible, hosting the Raphael web runner (a FastAPI-based AI agent interface), and managing user-level systemd services. It is a compact Lenovo ThinkCentre with an Intel i5-8500T, 16 GB RAM, and integrated UHD Graphics 630 (no discrete GPU), making it a CPU-only orchestration node rather than an inference node.

---

## Hardware Profile

| Component | Detail |
|-----------|--------|
| **Node** | `ai-master` (`192.168.1.102`) |
| **Chassis** | Lenovo ThinkCentre (10T8S2BC00, board 312D) |
| **CPU** | Intel Core i5-8500T @ 2.10 GHz (6c/6t, max 3.5 GHz) |
| **RAM** | 16 GB DDR4-2666 (SK Hynix, single DIMM) |
| **Storage** | 238.5 GB Lenovo NVMe 2280S SSD |
| **GPU** | Intel UHD Graphics 630 (integrated) |
| **Network** | Intel I219-V GbE (`eno1`, 1000 Mb/s) |
| **BIOS** | LENOVO M1UKT28A (2019-02-18) |

> **Note:** The second DIMM slot (ChannelB-DIMM0) is empty, leaving a clear upgrade path to 32 GB. There is no discrete GPU, so all AI inference workloads are routed to other nodes (e.g., `maynard-Z170N-Gaming-5` with a GTX 1080 Ti running `llama-server`).

---

## Role in the Cluster

Per `ARCHITECTURE.md`, the homelab assigns each node a role slot. The AI Master Node fills the **Control Plane** slot:

| Role Slot | Hostname | Responsibilities |
|-----------|----------|------------------|
| **Control Plane** | `ai-master` (`192.168.1.102`) | Stateless Raphael control plane (`raphael-web`), Ansible controller (`~/homelab-iac`) |
| **Sensory & RAG Hub** | `orin-nano` | Fast triage router, STT/TTS, Qdrant + `raphael-rag`, OtterWiki, NFS |
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) for fast code & ops tasks |
| **Tier-2 Deep Strategist** | `agx-orin` | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, vision/ML offload |

The AI Master Node is explicitly **stateless** — it does not store model weights or vector databases. It orchestrates and delegates.

---

## What Is Installed & Configured

The node is provisioned via the Ansible playbook `homelab-iac/playbooks/ai-master.yml`. Here's what it sets up:

### 1. Control-Plane Packages

Installed via `apt`:

| Package | Purpose |
|---------|---------|
| `ansible` | Infrastructure-as-Code orchestration engine |
| `git` | Version control for repo operations |
| `jq` | JSON processing for tool pipelines |
| `python3-venv` | Python virtual environment support |

### 2. Directory Structure

The playbook creates the following directories under user `maynard`:

- `~/homelab-iac` — the Ansible IaC repository (cloned from Git)
- Service directories for user-level systemd units

### 3. Raphael Web Runner (`raphael-web`)

The core service on this node. It is a **FastAPI-based AI agent interface** that:

- Accepts user prompts via a web UI or API
- Runs a **4-phase state machine** (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) to process each request
- Delegates inference to Tier-1 (`maynard-Z170N-Gaming-5`) or Tier-2 (`agx-orin`) nodes via `llama-server` endpoints
- Enforces a **tool safety invariant** — mutating tools are gated by `harness_policy.MUTATING_TOOLS` to prevent unintended side effects
- Includes a **2-stage stall abort** watchdog and ticket deduplication with max-seq IDs and secret redaction for safe operation

### 4. Offload Thread State

A dedicated playbook (`offload-thread-state.yml`) manages thread state offloading to `ai-master`, using `ansible.builtin.lineinfile` to configure state paths. This keeps conversation context and agent state centralized on the control plane.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Provisioning:** `ansible-playbook homelab-iac/playbooks/ai-master.yml` installs packages, creates directories, and configures systemd units.
2. **Service Bringup:** Follows the standard SOP from `service-bringup-sop.md` — prepare directory, deploy via playbook, start/enable via systemd, verify health and logs.
3. **Post-Deployment:** Changes are committed to `homelab-iac` and the wiki is updated.

### Data Flows

- **Inbound:** User requests hit `raphael-web` (FastAPI) on `ai-master`.
- **Outbound (Inference):** The 4-phase state machine routes prompts to `llama-server` on `maynard-Z170N-Gaming-5` (fast tasks) or `agx-orin` (deep reasoning).
- **RAG Sync:** `sync_rag` runs on every commit, syncing OtterWiki and Qdrant on `orin-nano`. Deleted document paths are sent during incremental sync. When verified lessons match, `rag_search` runs inline.
- **State Management:** Thread state is offloaded to `ai-master` via the `offload-thread-state.yml` playbook, keeping the control plane as the single source of truth for agent context.

### Recent Hardening (from Git history)

- **Tool Safety Invariant:** Synced with `harness_policy.MUTATING_TOOLS` to ensure destructive operations are explicitly gated.
- **Watchdog Improvements:** 2-stage stall abort prevents hung agent sessions; ticket deduplication avoids duplicate alerts; secret redaction prevents credential leakage in logs.
- **Harness Refactor:** The monolithic agent loop was extracted into a clean 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE), improving auditability and rollback.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire node is provisioned declaratively via Ansible playbooks — no manual SSH config. |
| **RAG** | Retrieval-Augmented Generation | `sync_rag` keeps the vector store fresh so the agent can ground answers in current docs. |
| **STT** | Speech-to-Text | Hosted on `orin-nano`, not this node — the AI Master delegates audio transcription. |
| **TTS** | Text-to-Speech | Same as STT — delegated to `orin-nano` for voice output. |
| **NVMe** | Non-Volatile Memory Express | The SSD protocol; faster than SATA, used for the 238.5 GB boot drive. |
| **GbE** | Gigabit Ethernet | The `eno1` NIC runs at 1000 Mb/s — sufficient for orchestration traffic but not for model weight transfers. |
| **VGA** | Video Graphics Array | The PCI device class for the integrated UHD 630 GPU — present but not used for compute. |
| **SATA** | Serial ATA |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:08 AM EST.*
