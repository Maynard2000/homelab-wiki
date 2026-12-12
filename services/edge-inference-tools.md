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

> **Note:** Exact IPv4 addresses resolve dynamically from `inventory.json` and `profile_infra.yaml` per `DIR-006`. Canonical Git Files were not provided for this page revision, so IP addresses are marked TBD.

---

## 2. What Each Service Does (Plain English)

### Tier-0: Control Plane (`ai-master`)

`raphael-web` is the stateless brain. It receives user requests, decides which tier should handle them, and orchestrates tool calls using a **4-phase state machine** (PLAN → VALIDATE → EXECUTE → UPDATE_STATE). It never loads model weights itself. Ansible playbooks live here in `~/homelab-iac`, making it the single IaC controller for the entire fleet.

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

Runs `llama-server` with Qwen GGUF models on bare-metal GPU. This is the workhorse for everyday queries, code generation, and tool-loop interactions where low latency and high token throughput matter most. Think of it as the "quick responder."

### Tier-2: Deep Strategist (`agx-orin`)

Handles high-context deep reasoning with 32B-class models. Also runs **Qwen2.5-VL-7B** for vision tasks—analyzing screenshots, diagrams, and terminal captures. Serves as a Qdrant/RAG mirror for redundancy. This tier handles the "think hard" workloads.

### Sensory & RAG Hub (`orin-nano`)

The sensory gateway:
- **`raphael-router`** — Fast triage routing, deciding which tier handles each request
- **STT/TTS** — Speech-to-text and text-to-speech via `raphael-stt`/`raphael-tts`
- **Qdrant + `raphael-rag`** — Vector database and retrieval-augmented generation pipeline
- **OtterWiki** — Knowledge base synced on every commit (per recent commit `aafa184`)
- **NFS** — Network file sharing for cross-node data access

---

## 3. How It's Deployed & Wired Together

### Deployment Method

All infrastructure is managed via **Ansible** from `ai-master` using the `~/homelab-iac` repository. Node addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml` (per design decision `DIR-006`). Hostnames are abstracted behind address variables (per `DIR-008`).

### Data Flow Architecture

1. **User request** → `ai-master` (`raphael-web`)
2. **Triage** → `orin-nano` (`raphael-router`) classifies request complexity
3. **Routing decision:**
   - Simple/fast → `maynard-Z170N-Gaming-5` (Tier-1)
   - Complex/vision → `agx-orin` (Tier-2)
4. **RAG augmentation** → `orin-nano` (Qdrant) provides context retrieval
5. **Response** flows back through control plane

### Recent Infrastructure Changes

- **RAG sync pipeline** (`sync_rag`) now includes OtterWiki and syncs Qdrant on every commit (`aafa184`)
- **Incremental sync** sends deleted document paths to keep vector store clean (`dfe0085`)
- **Harness refactored** to a 4-phase state machine for safer tool execution (`3b90bcc`)
- **Watchdog hardening** with 2-stage stall abort and ticket dedup (`dac8ccd`)
- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` (`f29edaa`)

### Wiki Planning

The wiki system uses `_wiki_planner.py` and `curate_wiki.py` in the lab-runner tools directory, invoked via a "watch" mechanism for automated content curation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | Ansible playbooks in `~/homelab-iac` make the entire fleet reproducible and version-controlled |
| **RAG** | Retrieval-Augmented Generation | Qdrant vector search on `orin-nano` grounds LLM responses in local knowledge |
| **STT** | Speech-to-Text | `raphael-stt` on `orin-nano` converts voice input to text for processing |
| **TTS** | Text-to-Speech | `raphael-tts` on `orin-nano` generates voice responses |
| **NFS** | Network File System | Enables cross-node file sharing between inference tiers |
| **GGUF** | GPT-Generated Unified Format | Quantized model format used by `llama-server` on Tier-1 for efficient GPU inference |
| **LAN** | Local Area Network | All inference stays local—no cloud API calls |
| **IaC** | Infrastructure as Code | Single source of truth via Ansible |
| **KV-cache** | Key-Value Cache | GPU memory optimization for long-context inference on Tier-2 |
| **OOM** | Out of Memory | Critical failure mode when models exceed GPU VRAM—drives tier separation |
| **TTL** | Time to Live | Relevant for cache invalidation and RAG document freshness |
| **4-Phase State Machine** | PLAN→VALIDATE→EXECUTE→UPDATE_STATE | Harness pattern ensuring safe, auditable tool execution before mutations occur |
| **MUTATING_TOOLS** | — | Subset of tools that modify state; safety invariant ensures they're only called after validation |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:21 AM EST.*
