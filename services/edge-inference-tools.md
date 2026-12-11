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

> **Note:** Exact IPv4 addresses resolve dynamically from `inventory.json` and `profile_infra.yaml` (accessible via the `read_inventory` tool). The Canonical Git Files do not contain static IP assignments for these nodes.

---

## 2. What Each Service Does

### `llama-server` (Tier-1 & Tier-2)

`llama-server` is the inference backend used on both `maynard-Z170N-Gaming-5` and `agx-orin`. It serves GGUF-quantized models (e.g., `Qwen4-35B-A3B-UD-IQ4_XS`) and exposes an OpenAI-compatible API. The Tier-1 node handles fast tactical queries; Tier-2 escalates complex reasoning that requires larger context windows or deeper chain-of-thought.

### `raphael-router` (Triage)

The fast triage router on `orin-nano` classifies incoming requests and decides which tier should handle them. This prevents the Deep Strategist from being bogged down by simple queries and keeps latency low for everyday interactions.

### `raphael-rag` + Qdrant (Sensory Hub)

Qdrant runs on `orin-nano` as the primary vector database. The `sync_rag` pipeline (updated in recent commits) now includes OtterWiki documents and sends deleted document paths during incremental syncs. Qdrant is mirrored to `agx-orin` for redundancy and local access.

### Vision Analysis (`vision_analyze.py`)

A Python-based tool plugin invoked by the LLM agent on `ai-master`. It routes image inputs to the AGX Orin's Qwen2.5-VL-7B model for understanding screenshots, diagrams, and terminal captures.

### Harness State Machine

Recent refactoring extracted a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) that governs how the agent processes tool invocations. This ensures mutations are validated before execution and state is updated atomically.

---

## 3. How It's Wired Together

### Data Flow

1. **User request** arrives at `raphael-web` on `ai-master` (control plane).
2. **Triage routing** via `raphael-router` on `orin-nano` classifies the request.
3. **Fast queries** route to `maynard-Z170N-Gaming-5` (`llama-server`, Tier-1).
4. **Complex/vision queries** escalate to `agx-orin` (`llama-server` + Qwen2.5-VL-7B, Tier-2).
5. **RAG lookups** hit Qdrant on `orin-nano`, with results fed back into the prompt context.
6. **Tool invocations** (e.g., `vision_analyze.py`, `stage_netboot.py`) are registered on `ai-master` and executed through the 4-phase harness state machine.

### Deployment & Configuration

- **Ansible playbooks** in `~/homelab-iac` on `ai-master` manage node configuration.
- **`profile_infra.yaml`** defines infrastructure profiles and node roles.
- **`inventory.json`** provides the authoritative hostname-to-IP mapping.
- **`config.py`** and **`router_triage.py`** on the lab-runner control inference routing logic.
- **Wiki pages** are auto-generated via `_wiki_planner.py`, which watches relevant source files and triggers RAG-backed content updates on commit.

### Recent Changes (from Git)

- `sync_rag` now includes OtterWiki and sends deleted document paths for incremental syncs.
- The harness was refactored into a 4-phase state machine for safer tool execution.
- Watchdog improvements: 2-stage stall abort, ticket deduplication, and secret redaction.
- Tool safety invariant synced with `harness_policy.MUTATING_TOOLS`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **RAG** | Retrieval-Augmented Generation | Feeds relevant documents into LLM context via Qdrant vector search |
| **GGUF** | GPT-Generated Unified Format | Quantized model file format used by `llama-server` |
| **STT** | Speech-to-Text | Voice input pipeline on `orin-nano` |
| **TTS** | Text-to-Speech | Voice output pipeline on `orin-nano` |
| **NFS** | Network File System | Shared storage served from `orin-nano` |
| **NLP** | Natural Language Processing | Umbrella term for the inference/vision workloads |
| **GPU** | Graphics Processing Unit | Hardware accelerator for model inference |
| **VRAM** | Video RAM | Dedicated GPU memory; determines model size limits |
| **LAN** | Local Area Network | The private network all services communicate over |
| **IaC** | Infrastructure as Code | Ansible playbooks in `homelab-iac` for reproducible setup |
| **API** | Application Programming Interface | OpenAI-compatible endpoint exposed by `llama-server` |
| **ML** | Machine Learning | Broader category encompassing vision and inference |
| **KV-cache** | Key-Value Cache | GPU memory used to store attention keys/values during inference; limits context length |

**Key Concepts:**

- **3-Tier Asymmetric Architecture:** Separates fast tactical inference (Tier-1) from deep strategic reasoning (Tier-2), with a stateless control plane (Tier-0) orchestrating both.
- **4-Phase State Machine:** `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` ensures tool mutations are safe and auditable.
- **Local-First Privacy:** No external API calls—all inference stays on the LAN/Tailscale.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:39 AM EST.*
