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

> **Note:** Exact IP addresses resolve dynamically from `inventory.json` and `profile_infra.yaml` per `DIR-006`. Live addresses are not hardcoded in documentation.

---

## 2. What Each Service Does (Plain English)

### Tier-0: Control Plane (`ai-master`)

`raphael-web` is the stateless brain. It receives user requests, decides which tier should handle them, and orchestrates tool calls. It runs Ansible playbooks from `~/homelab-iac` to manage the rest of the fleet. It never holds model weights or vector data itself—keeping it lightweight and fast to reboot.

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

`llama-server` serves quantized Qwen GGUF models at high token throughput. This is the workhorse for everyday code generation, ops scripting, and tool-loop interactions where latency matters more than depth.

### Tier-2: Deep Strategist (`agx-orin`)

Handles two specialized workloads:

- **Vision analysis** via Qwen2.5-VL-7B—interprets screenshots, architecture diagrams, and terminal captures.
- **Deep reasoning** via a 32B-class model for complex multi-file code surgery and long-context planning.
- Also mirrors Qdrant/RAG data for redundancy.

### Sensory & RAG Hub (`orin-nano`)

The sensory nervous system of the homelab:

- **`raphael-router`** — fast triage that classifies incoming requests and routes them to the correct tier.
- **STT/TTS** (`raphael-stt` / `raphael-tts`) — speech-to-text and text-to-speech for voice interactions.
- **Qdrant + `raphael-rag`** — vector database and retrieval-augmented generation pipeline. Includes OtterWiki sync (recently added in commit `aafa184`).
- **NFS** — network file sharing for model weights and shared datasets.

---

## 3. How It's Deployed & Wired Together

### Deployment Method

All infrastructure is managed via **Ansible playbooks** in `~/homelab-iac`, executed from `ai-master`. Node addresses and profiles resolve from:

- `inventory.json` — live host/IP mapping
- `profile_infra.yaml` — role assignments and hardware specs

### RAG Sync Pipeline (Recent Changes)

Recent commits show an active RAG sync evolution:

- **Incremental sync** (`dfe0085`): Deleted document paths are now sent during `sync_rag`, keeping the vector store clean.
- **OtterWiki inclusion** (`aafa184`): OtterWiki content is now part of `sync_rag` and Qdrant is synced on every commit.
- **Inline search** (`c3af6f0`): `rag_search` stays inline when verified lessons match, reducing round-trips.

### Harness State Machine

The tool harness follows a **4-phase state machine** (commit `3b90bcc`):

1. **PLAN** — determine what action to take
2. **VALIDATE** — check safety invariants (including `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`)
3. **EXECUTE** — run the tool
4. **UPDATE_STATE** — record results

### Watchdog & Ticketing

Recent hardening (`dac8ccd`) added:

- 2-stage stall abort for hung inference
- Ticket deduplication with max-seq IDs
- Secret redaction in logs

### Data Flow Summary

```
User Request → ai-master (raphael-web)
  → orin-nano (raphael-router triage)
    → maynard-Z170N-Gaming-5 (fast inference) OR
    → agx-orin (deep reasoning / vision)
  → orin-nano (Qdrant RAG lookup if needed)
  → Response back through control plane
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **RAG** | Retrieval-Augmented Generation | Core pattern: fetch relevant docs from Qdrant before generating, grounding responses in your own data |
| **STT** | Speech-to-Text | Converts voice input to text for processing (`raphael-stt` on `orin-nano`) |
| **TTS** | Text-to-Speech | Converts responses back to audio for voice output (`raphael-tts`) |
| **NFS** | Network File System | Shares model weights and datasets across nodes without duplication |
| **GGUF** | GPT-Generated Unified Format | Quantized model format used by `llama-server` for efficient local inference |
| **IaC** | Infrastructure as Code | Ansible playbooks in `~/homelab-iac` define all node configs declaratively |
| **LAN** | Local Area Network | All inference stays on-prem—no cloud API calls |
| **VL** | Vision-Language | Model class (Qwen2.5-VL-7B) that can both see images and generate text |
| **KV-cache** | Key-Value Cache | GPU memory holding attention keys/values during inference; determines context length limits |
| **OOM** | Out of Memory | Critical failure mode when model weights + KV-cache exceed VRAM; watchdog helps detect stalls |
| **TTL** | Time to Live | Relevant for cache invalidation and ticket expiry in the watchdog system |
| **NFS** | Network File System | Enables `orin-nano` to serve shared storage to other tiers |
| **DIR-006** | Decision Index Record 006 | Architecture decision: addresses resolve dynamically from inventory, not hardcoded |
| **DIR-0

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:10 AM EST.*
