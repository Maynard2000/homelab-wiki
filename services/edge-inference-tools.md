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

`raphael-web` is the stateless brain. It receives user requests, decides which tier should handle them, and orchestrates tool calls. It runs Ansible playbooks from `~/homelab-iac` to manage the rest of the fleet. It never stores model weights or vector data itself—keeping it lightweight and fast to reboot.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

`llama-server` serves quantized Qwen GGUF models at high token throughput. This is the workhorse for everyday code generation, ops scripting, and tool-loop interactions where latency matters more than depth. Bare-metal deployment means no container overhead—direct GPU access.

### Tier-2 — Deep Strategist (`agx-orin`)

Runs a 32B-class reasoning model for complex, multi-step planning tasks. Also hosts **Qwen2.5-VL-7B** for vision analysis (screenshots, diagrams, terminal captures). Doubles as a Qdrant/RAG mirror for redundancy.

### Sensory & RAG Hub (`orin-nano`)

- **`raphael-router`** — Fast triage: classifies incoming requests and routes them to the appropriate tier.
- **`raphael-stt` / `raphael-tts`** — Speech-to-text and text-to-speech for voice interactions.
- **Qdrant + `raphael-rag`** — Primary vector database and retrieval-augmented generation pipeline. Serves OtterWiki content and syncs on every commit.
- **NFS** — Network file sharing for shared datasets.

---

## 3. How It's Deployed & Wired Together

### Deployment Method

All infrastructure is managed via **Ansible playbooks** in `~/homelab-iac` on `ai-master`. Node addresses and specs resolve dynamically from:

- `inventory.json` — live host/IP mapping
- `profile_infra.yaml` — role assignments and hardware profiles

### RAG Sync Pipeline

Recent commits show the RAG pipeline is actively maintained:

- **Incremental sync** (`sync_rag`) now sends deleted document paths to keep the vector store clean.
- **OtterWiki** is included in `sync_rag` and triggers a Qdrant sync on every commit.
- **Inline `rag_search`** is kept when verified lessons match, avoiding redundant lookups.

### Harness State Machine

The inference harness follows a **4-phase state machine**:

1. **PLAN** — Determine what action to take
2. **VALIDATE** — Check safety invariants (tool safety synced with `harness_policy.MUTATING_TOOLS`)
3. **EXECUTE** — Run the tool or inference
4. **UPDATE_STATE** — Record results and advance

### Data Flow Summary

```
User Request → ai-master (raphael-web)
  → orin-nano (raphael-router triage)
    → maynard-Z170N-Gaming-5 (fast inference) OR agx-orin (deep reasoning/vision)
  → orin-nano (Qdrant RAG lookup if needed)
  → Response back through control plane
```

### Watchdog & Safety

Recent hardening added a **2-stage stall abort** mechanism and ticket deduplication with max-seq IDs and secret redaction—ensuring long-running inference tasks don't hang indefinitely.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **RAG** | Retrieval-Augmented Generation | Core pipeline—vector search augments LLM responses with relevant context from OtterWiki and docs |
| **STT** | Speech-to-Text | Voice input processing on `orin-nano` |
| **TTS** | Text-to-Speech | Voice output generation on `orin-nano` |
| **NFS** | Network File System | Shared file access between nodes for datasets |
| **GGUF** | GPT-Generated Unified Format | Quantized model format used by `llama-server` on Tier-1 |
| **VL** | Vision-Language | Multimodal model capability (Qwen2.5-VL-7B) for image understanding |
| **NLP** | Natural Language Processing | Umbrella term for the inference tasks handled across tiers |
| **GPU** | Graphics Processing Unit | Hardware accelerator enabling fast inference on Tier-1 and Tier-2 |
| **IaC** | Infrastructure as Code | Ansible playbooks in `~/homelab-iac` manage all node configuration |
| **LAN** | Local Area Network | All inference stays on-prem—no cloud APIs |
| **KV-cache** | Key-Value Cache | GPU memory used to store attention keys/values during inference; drives context length limits |
| **MoE** | Mixture of Experts | Architecture pattern where only a subset of model parameters activate per token, enabling larger models at lower compute cost |
| **OOM** | Out of Memory | Critical failure mode when model weights + KV-cache exceed GPU VRAM |
| **TTL** | Time to Live | Expiry duration for cached entries; relevant for RAG cache invalidation |
| **PXE** | Preboot Execution Environment | Network boot protocol; relevant for provisioning new edge nodes |
| **AST** | Abstract Syntax Tree | Structural representation of code; used in code analysis tool loops |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:41 PM EST.*
