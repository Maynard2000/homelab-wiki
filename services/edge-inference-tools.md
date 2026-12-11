# Edge Inference & Vision Tools

## Overview

The homelab's edge inference and vision capabilities are distributed across a **3-tier asymmetric architecture**, with specialized hardware handling different workload classes. The system follows a **local-first privacy** philosophy—all inference, vision analysis, and related services run 100% on the LAN and over Tailscale HTTPS, never touching external APIs.

The architecture splits into three tiers:

- **Tier-0 (Control Plane):** `ai-master` handles stateless Raphael orchestration, Ansible playbooks, and tool registries—never heavy model weights or vector databases.
- **Tier-1 (Fast Tactician):** `maynard-Z170N-Gaming-5` runs bare-metal GPU inference via `llama-server` for fast code and ops tasks.
- **Tier-2 (Deep Strategist):** `agx-orin` handles high-context deep reasoning, vision/ML offload, and serves as a Qdrant/RAG mirror.
- **Sensory & RAG Hub:** `orin-nano` provides fast triage routing, STT/TTS, Qdrant vector search, and OtterWiki.

---

## 1. What Is Installed & Configured

| Component | Host (`IP`) | Model / Tool | Purpose |
|:---|:---|:---|:---|
| **Vision Analysis** | `agx-orin` (IP TBD) | Qwen2.5-VL-7B | Image understanding—screenshots, diagrams, terminal captures |
| **Heavy Reasoning** | `agx-orin` (IP TBD) | 32B-class reasoning model | Complex planning, multi-file code surgery |
| **Fast Inference** | `maynard-Z170N-Gaming-5` (IP TBD) | `llama-server` (Qwen GGUF) | Everyday queries, tool loops at high token rates |
| **Triage Router** | `orin-nano` (IP TBD) | `raphael-router` | Fast triage routing, STT/TTS |
| **RAG Hub** | `orin-nano` (IP TBD) | Qdrant + `raphael-rag` | Vector search, OtterWiki, NFS |
| **Control Plane** | `ai-master` (IP TBD) | `raphael-web` | Stateless orchestration, Ansible controller |

> **Note:** Exact IPv4 addresses resolve dynamically from `inventory.json` and `profile_infra.yaml` per design decision `DIR-006`. Live addresses are never hardcoded in documentation.

---

## 2. What Each Service Does (Plain English)

### `raphael-web` — Control Plane (Tier-0)

The brain that never gets its hands dirty. `raphael-web` on `ai-master` handles:

- **Stateless orchestration** of Raphael sessions—routing user intent to the right inference tier.
- **Ansible controller** role, pulling from `~/homelab-iac` to manage fleet configuration.
- **Tool registry** management, including the 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) extracted in recent refactoring.
- **Tool safety invariants** synced with `harness_policy.MUTATING_TOOLS` to prevent unauthorized mutations.

It holds no model weights, no vector databases—just routing logic and orchestration state.

### `llama-server` — Fast Tactician (Tier-1)

`maynard-Z170N-Gaming-5` runs `llama-server` with Qwen GGUF models for:

- **High token-rate inference** for everyday code generation, ops scripting, and quick Q&A.
- **Tool-loop execution** where Raphael needs rapid back-and-forth with function calls.
- Bare-metal deployment means no containerization overhead—direct GPU access for lowest latency.

### Deep Strategist (Tier-2)

`agx-orin` handles the heavy lifting:

- **32B-class reasoning models** for complex planning, multi-file code surgery, and architectural decisions that need deep context windows.
- **Vision/ML offload** via Qwen2.5-VL-7B for image understanding—screenshots, diagrams, terminal captures.
- **Qdrant/RAG mirror** providing a secondary vector search endpoint for redundancy and load distribution.

### Sensory & RAG Hub

`orin-nano` is the homelab's sensory nervous system:

- **`raphael-router`** — Fast triage routing that classifies incoming requests and dispatches them to the appropriate tier (Tier-1 for quick tasks, Tier-2 for deep reasoning).
- **STT/TTS** (`raphael-stt` / `raphael-tts`) — Speech-to-text and text-to-speech for voice interactions.
- **Qdrant + `raphael-rag`** — Primary vector database and RAG (Retrieval-Augmented Generation) pipeline. Recent commits show `sync_rag` now includes OtterWiki and sends deleted document paths during incremental sync.
- **NFS** — Network File System exports for shared storage access across the fleet.

---

## 3. How It's Deployed & Wired Together

### Deployment Method

All infrastructure is managed via **Infrastructure as Code (IaC)** using Ansible playbooks stored in `~/homelab-iac` on `ai-master`. Node addresses and specs resolve dynamically from:

- `inventory.json` — canonical host/IP mapping
- `profile_infra.yaml` — role assignments and hardware profiles

This follows design decisions `DIR-006` (dynamic address resolution) and `DIR-008` (no hardcoded IPs in docs).

### Data Flow Architecture

```
User Request
    │
    ▼
ai-master (raphael-web) ──► orin-nano (raphael-router)
    │                              │
    │         ┌────────────────────┤
    │         ▼                    ▼
    │   Tier-1 (maynard)    Tier-2 (agx-orin)
    │   Fast inference      Deep reasoning
    │         │                    │
    │         └────────┬───────────┘
    │                  ▼
    └────────── orin-nano (Qdrant/RAG)
                Vector search + context
```

### Recent Infrastructure Changes

From recent commits:

- **`sync_rag` enhancements:** Now includes OtterWiki in sync and sends deleted document paths during incremental sync—ensuring the vector database stays consistent with the wiki.
- **Qdrant sync on every commit:** Automated vector index updates triggered by git commits.
- **4-phase state machine:** The harness was refactored into `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, making tool execution more predictable and auditable.
- **Tool safety invariants:** `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS` to prevent accidental destructive operations.
- **Watchdog hardening:** 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction for operational reliability.

### Network Topology

All inter-node communication occurs over:
- **LAN** for local inference traffic (low latency)
- **Tailscale HTTPS** for remote access (encrypted, zero-trust)

No external API calls are made for inference—everything runs locally.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **RAG** | Retrieval-Augmented Generation | The core pattern where vector search (Qdrant) retrieves relevant context before LLM inference—keeps answers grounded in your actual docs/wiki |
| **STT** | Speech-to-Text | Converts voice input to text for Raphael processing (`raphael-stt` on `orin-nano`) |
| **TTS** | Text-to-Speech | Converts Raphael's text responses to audio output (`raphael-tts` on `orin-nano`) |
| **NFS** | Network File System | Shared storage protocol allowing nodes to access common files across the LAN |
| **IaC** | Infrastructure as Code | Ansible playbooks in `~/homelab-iac`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:42 PM EST.*
