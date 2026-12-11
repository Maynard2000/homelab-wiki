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

## 2. What Each Service Does in Plain English

### `raphael-web` (Control Plane — `ai-master`)

The brain that never gets its hands dirty. `raphael-web` receives user requests, decides which tier should handle them, and orchestrates the full request lifecycle. It runs the Ansible controller from `~/homelab-iac`, meaning all infrastructure changes flow through this node. It holds no model weights and no vector databases—it is purely stateless orchestration.

### `llama-server` on `maynard-Z170N-Gaming-5` (Tier-1 Fast Tactician)

A bare-metal GPU inference server running quantized Qwen models in GGUF format. This is the workhorse for everyday queries, tool-calling loops, and code generation. Because it runs on dedicated GPU hardware without container overhead, it delivers high token throughput for latency-sensitive tasks.

### `llama-server` on `agx-orin` (Tier-2 Deep Strategist)

Handles high-context deep reasoning with a 32B-class model. When a task requires multi-file code surgery, complex planning, or vision analysis (via Qwen2.5-VL-7B), the request is routed here. This node also mirrors Qdrant for RAG resilience and handles ML offload workloads.

### `raphael-router` on `orin-nano` (Sensory & RAG Hub)

The fast triage layer. Incoming requests hit the router first, which classifies them and dispatches to the appropriate tier. This node also runs:

- **STT/TTS** (`raphael-stt` / `raphael-tts`): Speech-to-text and text-to-speech for voice interactions
- **Qdrant + `raphael-rag`**: Primary vector database for retrieval-augmented generation
- **OtterWiki**: Local wiki knowledge base, synced on every commit
- **NFS**: Network file sharing for distributed data access

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All infrastructure is managed via **Ansible playbooks** from the `homelab-iac` repository on `ai-master`. Node addresses and specs are resolved dynamically from:

- `inventory.json` — live host inventory
- `profile_infra.yaml` — infrastructure profiles

This follows design decisions `DIR-006` (dynamic address resolution) and `DIR-008` (no hardcoded IPs in docs).

### Data Flow Architecture

1. **User request** → `raphael-web` on `ai-master`
2. **Triage** → `raphael-router` on `orin-nano` classifies and routes
3. **RAG lookup** → Qdrant on `orin-nano` (with `agx-orin` as mirror)
4. **Inference** → Routed to `maynard` (fast) or `agx-orin` (deep)
5. **Response** → Back through control plane to user

### Recent Infrastructure Changes (from Git)

- **Harness state machine refactored** to a 4-phase model: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`
- **RAG sync improvements**: `sync_rag` now includes OtterWiki and syncs Qdrant on every commit; deleted document paths are sent during incremental sync
- **Watchdog hardening**: 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction added
- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS`

### Network Topology

All inter-node communication occurs over the LAN or Tailscale mesh VPN. No inference traffic leaves the network. The NFS share on `orin-nano` provides distributed file access across tiers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **RAG** | Retrieval-Augmented Generation | Core pattern—Qdrant stores embeddings, `raphael-rag` retrieves context before inference |
| **STT** | Speech-to-Text | Voice input pipeline on `orin-nano` |
| **TTS** | Text-to-Speech | Voice output pipeline on `orin-nano` |
| **NFS** | Network File System | Shared storage across tiers from `orin-nano` |
| **GGUF** | GPT-Generated Unified Format | Quantized model format for efficient CPU/GPU inference |
| **LAN** | Local Area Network | All inference stays local—privacy by design |
| **VPN** | Virtual Private Network | Tailscale provides secure mesh connectivity |
| **IaC** | Infrastructure as Code | Ansible playbooks in `homelab-iac` manage all deployments |
| **ML** | Machine Learning | Vision/ML offload handled by `agx-orin` |
| **API** | Application Programming Interface | All services expose interfaces for orchestration |
| **NFS** | Network File System | Distributed file access across inference tiers |
| **DIR-006** | Design Intent Record 006 | Mandates dynamic IP resolution from inventory files |
| **DIR-008** | Design Intent Record 008 | Prohibits hardcoded IPs in documentation |

**Key Concept — 3-Tier Asymmetric Architecture:** Rather than one monolithic inference node, workloads are split by capability. Fast tasks hit the GPU-rich Tier-1, deep reasoning hits Tier-2, and triage happens at the edge. This mirrors real-world edge computing patterns where no single device excels at everything.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:07 AM EST.*
