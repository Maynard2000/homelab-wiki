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

> **Note:** Exact IPv4 addresses resolve dynamically from `inventory.json` and `profile_infra.yaml` per `DIR-006`. Live addresses are not hardcoded in documentation.

---

## 2. What Each Service Does (Plain English)

### Tier-0: Control Plane (`ai-master`)

`raphael-web` is the brain that never touches a GPU. It handles:

- **Stateless orchestration** — receives user requests, decides which tier should handle them, and routes accordingly.
- **Ansible controller** — the `~/homelab-iac` repository lives here; all infrastructure-as-code playbooks are executed from this node.
- **Tool registry** — maintains the catalog of available tools and their safety invariants (recently synced with `harness_policy.MUTATING_TOOLS` per commit `f29edaa`).

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

Runs `llama-server` with Qwen GGUF models on bare-metal GPU hardware. This is the workhorse for:

- **Everyday queries** — fast, low-latency responses for routine coding and ops tasks.
- **Tool loops** — high token-rate generation when Raphael needs to chain multiple tool calls together.

### Tier-2: Deep Strategist (`agx-orin`)

The heavy hitter for tasks that need depth over speed:

- **High-context deep reasoning** — 32B-class models handle complex planning and multi-file code surgery.
- **Vision/ML offload** — Qwen2.5-VL-7B processes screenshots, diagrams, and terminal captures.
- **Qdrant/RAG mirror** — maintains a secondary vector database mirror for redundancy and locality.

### Sensory & RAG Hub (`orin-nano`)

The always-on peripheral node:

- **Fast triage routing** (`raphael-router`) — quick classification of incoming requests to determine which tier should handle them.
- **STT/TTS** (`raphael-stt` / `raphael-tts`) — speech-to-text and text-to-speech for voice interfaces.
- **Qdrant + `raphael-rag`** — primary vector search engine powering retrieval-augmented generation.
- **OtterWiki** — recently added to `sync_rag` and synced to Qdrant on every commit (per commit `aafa184`).

---

## 3. How It's Deployed & Wired Together

### Deployment Method

All infrastructure is managed via **Ansible playbooks** from the `homelab-iac` repository on `ai-master`. Node addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml` (design decisions `DIR-006` and `DIR-008`).

### Recent Architectural Changes

The harness has been refactored into a **4-phase state machine** (commit `3b90bcc`):

1. **PLAN** — determine what action to take
2. **VALIDATE** — check safety invariants and tool permissions
3. **EXECUTE** — run the tool or inference
4. **UPDATE_STATE** — record results and update context

### RAG Sync Pipeline

Recent commits show an active RAG synchronization flow:

- `sync_rag` now includes **OtterWiki** and syncs to **Qdrant** on every commit (`aafa184`).
- Deleted document paths are sent during incremental sync (`dfe0085`), ensuring stale entries are pruned.
- `rag_search` stays inline when verified lessons match (`c3af6f0`), reducing unnecessary round-trips.

### Data Flow Summary

```
User Request
    → ai-master (raphael-web: orchestration, routing)
        → orin-nano (raphael-router: triage classification)
            → maynard-Z170N-Gaming-5 (fast inference)
            → agx-orin (deep reasoning / vision)
        → orin-nano (Qdrant: RAG retrieval)
    → Response assembled & returned
```

### Safety & Hardening

Recent commits (`dac8ccd`) added:
- **2-stage stall abort** in the watchdog system
- **Ticket dedup** and max-seq IDs for reliable task tracking
- **Secret redaction** to prevent credential leakage in logs

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **RAG** | Retrieval-Augmented Generation | Combines vector search with LLM generation; the homelab's Qdrant + `raphael-rag` pipeline on `orin-nano` powers this |
| **STT** | Speech-to-Text | Converts voice input to text; handled by `raphael-stt` on `orin-nano` |
| **TTS** | Text-to-Speech | Converts text output to audio; handled by `raphael-tts` on `orin-nano` |
| **GGUF** | GPT-Generated Unified Format | Quantized model format used by `llama-server` for efficient local inference |
| **NFS** | Network File System | Shared filesystem protocol; `orin-nano` serves NFS for cross-node file access |
| **IaC** | Infrastructure as Code | Ansible playbooks in `homelab-iac` define all infrastructure declaratively |
| **LAN** | Local Area Network | All inference stays on the local network—no cloud APIs |
| **ML** | Machine Learning | Vision and reasoning models on `agx-orin` fall under this umbrella |
| **GPU** | Graphics Processing Unit | Hardware accelerator enabling fast inference on `maynard` and `agx-orin` |
| **LLM** | Large Language Model | The core AI models (Q

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:55 AM EST.*
