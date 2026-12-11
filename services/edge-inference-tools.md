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

> **Note:** Exact IP addresses resolve dynamically from `inventory.json` and `profile_infra.yaml` per `DIR-006`. Canonical Git Files were not provided for this revision, so IPs remain marked TBD.

---

## 2. What Each Service Does (Plain English)

### Tier-0 — Control Plane (`ai-master`)

`raphael-web` is the stateless brain. It receives user requests, decides which tier should handle them, and orchestrates tool calls. It never loads model weights itself. It also serves as the **Ansible controller**, running playbooks from `~/homelab-iac` to configure every other node.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

`llama-server` runs a quantized Qwen model in GGUF format on bare-metal GPU hardware. This is the workhorse for everyday queries, code generation, and tool-use loops that need high token throughput with low latency. Think of it as the "quick thinker."

### Tier-2 — Deep Strategist (`agx-orin`)

This Jetson-based node runs a 32B-class reasoning model for complex, high-context tasks—multi-file code surgery, architectural planning, and deep analysis. It also hosts **Qwen2.5-VL-7B** for vision tasks: understanding screenshots, diagrams, and terminal captures. A secondary Qdrant/RAG mirror lives here for redundancy.

### Sensory & RAG Hub (`orin-nano`)

The smallest node punches above its weight:

- **`raphael-router`** — Fast triage that classifies incoming requests and routes them to the right tier.
- **STT/TTS** — Speech-to-text and text-to-speech services (`raphael-stt`, `raphael-tts`) for voice interactions.
- **Qdrant + `raphael-rag`** — Primary vector database and retrieval-augmented generation pipeline. This is where OtterWiki lives and where semantic search happens.
- **NFS** — Network file sharing for document storage that feeds the RAG pipeline.

---

## 3. How It's Wired Together

### Deployment

All nodes are provisioned via **Ansible** from `ai-master` using the `~/homelab-iac` repository. Host addresses and specs resolve from `inventory.json` and `profile_infra.yaml` (per design decision `DIR-006`), keeping IPs out of hardcoded docs (`DIR-008`).

### RAG Pipeline & Sync

Recent commits reveal the current RAG data flow:

- **`sync_rag`** runs on every commit and syncs to Qdrant. It now includes **OtterWiki** as a source (`aafa184`).
- **Incremental sync** sends deleted document paths so stale vectors are pruned (`dfe0085`).
- **`rag_search`** stays inline when verified lessons match, avoiding unnecessary round-trips (`c3af6f0`).

### Harness & Tool Safety

The inference harness uses a **4-phase state machine** (`3b90bcc`):

1. **PLAN** — Determine what tool/action to take
2. **VALIDATE** — Check against safety invariants
3. **EXECUTE** — Run the tool
4. **UPDATE_STATE** — Record results

Tool safety is enforced by syncing `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS` (`f29edaa`), ensuring the LLM never calls destructive tools without validation.

### Watchdog & Resilience

A 2-stage stall abort mechanism with ticket deduplication and max-sequence IDs (`dac8ccd`) prevents runaway inference loops. Secret redaction ensures credentials never leak into logs or tickets.

### Data Flow Summary

```
User Request
  → ai-master (raphael-web, orchestration)
    → orin-nano (raphael-router, triage)
      → maynard-Z170N-Gaming-5 (fast inference)
      → agx-orin (deep reasoning / vision)
    → orin-nano (Qdrant RAG lookup)
  → Response assembled, returned via LAN/Tailscale
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **RAG** | Retrieval-Augmented Generation | Combines vector search with LLM generation so Raphael can cite real docs instead of hallucinating. |
| **STT** | Speech-to-Text | Converts voice input to text for processing; runs on `orin-nano`. |
| **TTS** | Text-to-Speech | Converts responses back to audio for voice interactions. |
| **NFS** | Network File System | Shared storage that feeds documents into the RAG pipeline. |
| **GGUF** | GPT-Generated Unified Format | Quantized model format used by `llama-server` for efficient local inference. |
| **IaC** | Infrastructure as Code | Ansible playbooks in `~/homelab-iac` provision all nodes declaratively. |
| **LAN** | Local Area Network | All inference stays on-prem—no cloud APIs. |
| **VL** | Vision-Language | Model class (e.g., Qwen2.5-VL) that can understand both images and text. |
| **NFS** | Network File System | Document sharing protocol feeding the RAG sync pipeline. |
| **KV-cache** | Key-Value Cache | GPU memory holding attention keys/values during inference; determines max context length. |
| **OOM** | Out of Memory | Critical failure mode when model weights + KV-cache exceed VRAM; drives tier separation. |
| **TTL** | Time to Live | Expiry on cached vectors or sessions; stale entries are pruned via incremental sync. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:23 AM EST.*
