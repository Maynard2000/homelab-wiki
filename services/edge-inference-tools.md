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

### `raphael-web` — Control Plane (ai-master)

The brain that never gets its hands dirty. `raphael-web` receives user requests, decides which tier should handle them, and orchestrates tool calls. It runs the Ansible controller (`~/homelab-iac`) for infrastructure management. It holds **no model weights and no vector databases**—pure orchestration logic.

### `llama-server` — Fast Tactician (maynard-Z170N-Gaming-5)

A bare-metal GPU inference server running quantized Qwen GGUF models. This is the workhorse for everyday queries, code generation, and tool-use loops. It prioritizes **token throughput** over context depth—ideal for rapid back-and-forth interactions.

### `llama-server` — Deep Strategist (agx-orin)

A second inference instance tuned for **high-context, deep reasoning** tasks. Runs 32B-class models for complex planning, multi-file code surgery, and vision/ML offload. Also mirrors Qdrant for RAG redundancy.

### `raphael-router` — Triage Router (orin-nano)

A lightweight fast-triage service that classifies incoming requests and routes them to the appropriate tier. Also hosts **STT** (Speech-to-Text) and **TTS** (Text-to-Speech) pipelines for voice interactions.

### Qdrant + `raphael-rag` — RAG Hub (orin-nano)

The vector search backbone. Qdrant stores embeddings for Retrieval-Augmented Generation. `raphael-rag` handles document ingestion, incremental sync, and search. Recent commits show:

- **Incremental sync** now sends deleted document paths (`dfe0085`)
- **OtterWiki** is included in `sync_rag` and Qdrant syncs on every commit (`aafa184`)
- **Inline `rag_search`** is kept when verified lessons match (`c3af6f0`)

### Vision Analysis (agx-orin)

Qwen2.5-VL-7B provides image understanding for screenshots, diagrams, and terminal captures. This runs on the Deep Strategist tier, leveraging its GPU capacity for multimodal workloads.

---

## 3. How It's Deployed & Wired Together

### Deployment Method

All services are managed via **Ansible playbooks** from `ai-master`'s `~/homelab-iac` repository. Node addresses and specs resolve dynamically from:

- `inventory.json` — live host inventory
- `profile_infra.yaml` — infrastructure profile definitions

### Data Flow Architecture

1. **User request** → `raphael-web` (ai-master)
2. **Triage** → `raphael-router` (orin-nano) classifies request type
3. **Routing decision:**
   - Fast/simple → `llama-server` on maynard (Tier-1)
   - Deep/complex → `llama-server` on agx-orin (Tier-2)
   - Vision/image → agx-orin vision model
   - Voice → STT/TTS on orin-nano
4. **RAG enrichment** → `raphael-rag` queries Qdrant on orin-nano for relevant context
5. **Response** flows back through the control plane

### Recent Hardening & Refactors

- **4-phase state machine** extracted in the harness (`3b90bcc`): PLAN → VALIDATE → EXECUTE → UPDATE_STATE
- **2-stage stall abort** with ticket dedup and secret redaction (`dac8ccd`)
- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` (`f29edaa`)

### Network Topology

All inter-node communication stays on the LAN or Tailscale mesh VPN. No inference traffic leaves the homelab. NFS on orin-nano provides shared storage for model artifacts and RAG documents.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **RAG** | Retrieval-Augmented Generation | Enhances LLM responses with relevant documents from Qdrant vector store—keeps answers grounded in your actual infrastructure docs |
| **STT** | Speech-to-Text | Converts voice input to text for processing; hosted on orin-nano |
| **TTS** | Text-to-Speech | Generates voice responses; paired with STT for full voice interaction |
| **GGUF** | GPT-Generated Unified Format | Quantized model format used by `llama-server` for efficient local inference |
| **NFS** | Network File System | Shared storage protocol; orin-nano serves model artifacts and RAG docs across nodes |
| **VPN** | Virtual Private Network | Tailscale provides secure mesh networking between all nodes |
| **IaC** | Infrastructure as Code | Ansible playbooks in `~/homelab-iac` define all service deployments reproducibly |
| **LLM** | Large Language Model | The core AI models (Qwen variants) powering inference across tiers |
| **ML** | Machine Learning | Broader category covering vision models and inference workloads |
| **GPU** | Graphics Processing Unit | Hardware acceleration for model inference on maynard and agx-orin |
| **LAN** | Local Area Network | Private network where all inference traffic stays—no cloud dependency |
| **API** | Application Programming Interface | How services communicate with each other programmatically |
| **DIR-006** | Design Intent Record 006 | Decision that addresses resolve dynamically from inventory files, not hardcoded

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:27 PM EST.*
