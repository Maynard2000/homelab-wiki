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

> **Note:** IP addresses resolve dynamically from `inventory.json` and `profile_infra.yaml` per design decision `DIR-006`. Live addresses are not hardcoded in documentation.

---

## 2. What Each Service Does (Plain English)

### Tier-0: Control Plane (`ai-master`)

`raphael-web` is the brain that never touches a GPU. It handles:

- **Stateless orchestration** — receives user requests, decides which tier should handle them, and routes accordingly.
- **Ansible controller** — the `~/homelab-iac` repository lives here; all infrastructure-as-code playbooks are executed from this node.
- **Tool registry** — maintains the catalog of available tools and their safety invariants (recently hardened via `harness_policy.MUTATING_TOOLS` sync).

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

`llama-server` runs bare-metal GPU inference using Qwen GGUF models. This is the workhorse for:

- **Everyday queries** — fast, low-latency responses for routine coding and ops tasks.
- **Tool loops** — high token-rate generation for multi-step tool invocations where speed matters more than depth.

### Tier-2: Deep Strategist (`agx-orin`)

This node handles the heaviest workloads:

- **High-context deep reasoning** — a 32B-class model for complex planning and multi-file code surgery that requires sustained context windows.
- **Vision/ML offload** — Qwen2.5-VL-7B handles image understanding (screenshots, diagrams, terminal captures).
- **Qdrant/RAG mirror** — serves as a secondary vector database mirror for redundancy and load distribution.

### Sensory & RAG Hub (`orin-nano`)

The sensory gateway of the homelab:

- **Fast triage routing** (`raphael-router`) — quickly classifies incoming requests and routes them to the appropriate tier.
- **STT/TTS** (`raphael-stt` / `raphael-tts`) — speech-to-text and text-to-speech for voice interactions.
- **Qdrant + `raphael-rag`** — primary vector search engine powering retrieval-augmented generation.
- **OtterWiki** — recently added to `sync_rag` and synced to Qdrant on every commit (per commit `aafa184`).

---

## 3. How It's Deployed & Wired Together

### Infrastructure-as-Code

All nodes are managed via Ansible playbooks in `~/homelab-iac` on `ai-master`. Node addresses and specs resolve dynamically from:

- `inventory.json` — live host inventory
- `profile_infra.yaml` — infrastructure profiles

This follows design decisions `DIR-006` (dynamic resolution) and `DIR-008` (no hardcoded addresses in docs).

### RAG Pipeline & Sync

Recent commits reveal the current RAG data flow:

- **Incremental sync** (`sync_rag`) now sends deleted document paths to keep the vector store clean (commit `dfe0085`).
- **OtterWiki inclusion** — OtterWiki content is synced into Qdrant on every commit (commit `aafa184`).
- **Inline search optimization** — `rag_search` stays inline when verified lessons match, avoiding unnecessary round-trips (commit `c3af6f0`).

### Harness State Machine

The inference harness uses a **4-phase state machine** (commit `3b90bcc`):

1. **PLAN** — determine what action to take
2. **VALIDATE** — check safety invariants against `harness_policy.MUTATING_TOOLS`
3. **EXECUTE** — run the tool or inference
4. **UPDATE_STATE** — record results and update context

### Watchdog & Ticketing

Recent hardening (commit `dac8ccd`) added:

- **2-stage stall abort** — prevents hung inference from blocking the pipeline
- **Ticket dedup** — avoids duplicate issue creation
- **Max-seq IDs** — deterministic ticket ordering
- **Secret redaction** — sensitive data stripped from logs and tickets

### Data Flow Summary

```
User Request → ai-master (raphael-web)
  → orin-nano (raphael-router triage)
    → maynard-Z170N-Gaming-5 (fast inference) OR
    → agx-orin (deep reasoning / vision)
  → orin-nano (Qdrant RAG lookup)
  → ai-master (response assembly)
```

All traffic stays on LAN/Tailscale. No external API calls.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **RAG** | Retrieval-Augmented Generation | Core pattern: fetch relevant docs from Qdrant before generating, grounding responses in local knowledge |
| **STT** | Speech-to-Text | `raphael-stt` on `orin-nano` converts voice input to text for processing |
| **TTS** | Text-to-Speech | `raphael-tts` on `orin-nano` converts responses to audio for voice output |
| **NFS** | Network File System | `orin-nano` serves shared storage across nodes |
| **GGUF** | GPT-Generated Unified Format | Quantized model format used by `llama-server` for efficient local inference |
| **IaC** | Infrastructure as Code | Ansible playbooks in `~/homelab-iac` define all node configuration declaratively |
| **LAN** | Local Area Network | All inference traffic stays local—no cloud dependency |
| **ML** | Machine Learning | Vision and reasoning models on `agx-orin` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:34 PM EST.*
