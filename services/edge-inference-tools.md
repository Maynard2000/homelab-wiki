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

> **Note:** Exact IPv4 addresses resolve dynamically from `inventory.json` and `profile_infra.yaml` per design decision `DIR-006`. Live addresses are not hardcoded in documentation.

---

## 2. What Each Service Does (Plain English)

### Tier-0 — Control Plane (`ai-master`)

`raphael-web` is the brain that never gets its hands dirty with model weights. It orchestrates conversations, dispatches tool calls, and manages Ansible playbooks from `~/homelab-iac`. It routes requests to the appropriate inference tier based on task complexity.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

Runs `llama-server` with Qwen GGUF models on bare-metal GPU hardware. This is the workhorse for everyday queries, code generation, and tool-loop interactions where low latency and high token throughput matter most.

### Tier-2 — Deep Strategist (`agx-orin`)

Handles high-context deep reasoning with a 32B-class model for complex planning and multi-file code surgery. Also runs **Qwen2.5-VL-7B** for vision tasks—interpreting screenshots, diagrams, and terminal captures. Serves as a Qdrant/RAG mirror for redundancy.

### Sensory & RAG Hub (`orin-nano`)

The sensory gateway of the homelab:
- **`raphael-router`** — Fast triage that classifies incoming requests and routes them to the right tier
- **STT/TTS** (`raphael-stt`/`raphael-tts`) — Speech-to-text and text-to-speech for voice interactions
- **Qdrant + `raphael-rag`** — Vector database and retrieval-augmented generation pipeline
- **OtterWiki** — Local wiki knowledge base, synced into RAG on every commit
- **NFS** — Network file sharing for model weights and shared data

---

## 3. How It's Deployed & Wired Together

### Infrastructure as Code

All nodes are provisioned via **Ansible** from `ai-master` using the `~/homelab-iac` repository. Node addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml` (per `DIR-006`), meaning no hardcoded IPs in documentation or playbooks.

### RAG Sync Pipeline

Recent commits show an active RAG synchronization workflow:

- **`sync_rag`** runs on every commit, pushing document changes into Qdrant
- **Deleted document paths** are sent during incremental sync to keep the vector store clean
- **OtterWiki** is included in `sync_rag`, ensuring wiki content stays current in the vector database
- **`rag_search`** stays inline when verified lessons match, avoiding unnecessary round-trips

### Harness State Machine

The tool execution harness follows a **4-phase state machine**:

1. **PLAN** — Determine what action to take
2. **VALIDATE** — Check safety invariants (synced with `harness_policy.MUTATING_TOOLS`)
3. **EXECUTE** — Run the tool/action
4. **UPDATE_STATE** — Record results and advance conversation state

### Watchdog & Ticket System

Recent hardening added:
- **2-stage stall abort** — Detects and recovers from hung operations
- **Ticket dedup** — Prevents duplicate issue creation
- **Max-seq IDs** — Ensures unique, ordered ticket identifiers
- **Secret redaction** — Strips sensitive data from logs and tickets

### Data Flow Summary

```
User Request → ai-master (raphael-web)
    → orin-nano (raphael-router triage)
        → maynard-Z170N-Gaming-5 (fast inference)
        → agx-orin (deep reasoning / vision)
    → orin-nano (Qdrant RAG lookup)
    → ai-master (response assembly)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **RAG** | Retrieval-Augmented Generation | Augments LLM responses with relevant documents from Qdrant—keeps answers grounded in your local knowledge base |
| **STT** | Speech-to-Text | Converts voice input to text for processing; runs on `orin-nano` |
| **TTS** | Text-to-Speech | Converts responses to audio for voice output; runs on `orin-nano` |
| **NFS** | Network File System | Shares model weights and data across nodes without duplication |
| **GGUF** | GPT-Generated Unified Format | Quantized model format used by `llama-server` for efficient local inference |
| **IaC** | Infrastructure as Code | Ansible playbooks in `~/homelab-iac` provision all nodes reproducibly |
| **LAN** | Local Area Network | All inference stays on-premises—no cloud API calls |
| **VL** | Vision-Language | Model class (Qwen2.5-VL) that can interpret both images and text |
| **KV-cache** | Key-Value Cache | GPU memory storing attention keys/values during inference; drives context length limits |
| **MoE** | Mixture of Experts | Architecture where only a subset of model parameters activate per token, enabling larger models on constrained hardware |
| **OOM** | Out of Memory | Critical failure when GPU RAM is exhausted; the tiered architecture helps prevent this by routing appropriately |
| **TTL** | Time to Live | Expiry duration for cached data or DNS entries in the local network |
| **DIR-006** | Design Intent Record 006 | Architectural decision: resolve addresses dynamically from inventory, never hardcode IPs |
| **DIR-008** | Design Intent Record 008 | Architectural decision governing hostname

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:56 PM EST.*
