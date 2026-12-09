# Homelab Goals & 3-Tier Architecture — Deep Dive

## Overview

**Raphael** is a self-hosted, multi-tier AI homelab assistant and Infrastructure-as-Code orchestrator. Rather than running a single monolithic LLM on one machine, Raphael separates control-plane orchestration, sensory/memory I/O, fast tactical execution, and deep architectural reasoning across dedicated local hardware nodes. The entire stack runs 100% locally on the LAN and over Tailscale HTTPS—no cloud dependencies for inference, transcription, or semantic search.

The architecture promotes five core principles:

- **Zero memory & bandwidth contention** — heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same RAM or GPU memory.
- **Clean control plane** — the orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management; never heavy model weights or vector databases.
- **Reproducible IaC** — all worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution.
- **Right-sized inference speed vs. depth** — everyday queries execute at high token rates on dedicated discrete VRAM, while complex planning escalates to a 35B reasoning model.
- **Local-first privacy & resilience** — voice transcription, speech synthesis, semantic RAG search, and LLM inference all remain on-premises.

---

## Node Roles & Hardware Topology

| Node | Hardware | RAM | Role |
|:---|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T, no GPU | 15 GB | Control Plane |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, Orin GPU | 15.3 GB | Tier-0: Sensory & Memory |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti | 15.1 GB | Tier-1: Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, Orin GPU | 30 GB | Tier-2: Deep Strategist |
| `pihole` (`192.168.1.2`) | Pi 4B Rev 1.1 | 3.7 GB | DNS / PXE |
| `sandbox` (`192.168.1.99`) | Pi 4B Rev 1.5 | 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | Pi 4B Rev 1.5 | 7.6 GB | Edge Appliance |
| `pi4-worker-01` (`192.168.1.196`) | Pi 4B Rev 1.1 | 3.7 GB | PXE Worker |

---

## Service & Port Map

The orchestrator's `config.py` defines every endpoint Raphael routes to. Below is the full wiring:

| Service | Host | Port |
|:---|:---|:---|
| Router LLM (`qwen2.5-3b-router`) | `orin-nano` | 8085 |
| STT (Whisper) | `orin-nano` | 8001 |
| TTS (Speech Synthesis) | `orin-nano` | 8001 |
| Mapper (Semantic Search) | `orin-nano` | 8003 |
| Deep LLM (`Qwen4-35B-A3B`) | `agx-orin` | 8080 |
| Vision Model | `agx-orin` | 8082 |
| RAG / Embeddings | `agx-orin` | 8002 |
| Fast Tactician (`qwen2.5-coder-7b`) | `maynard-Z170N-Gaming-5` | 8080 |
| PXE HTTP Boot | `pihole` | 8081 |

**Key details per tier:**

- **Tier-0 (`orin-nano`):** Runs the lightweight router model (`qwen2.5-3b-router`) on port 8085 for intent classification, plus Whisper STT (8001), TTS (8880), and a semantic mapper (8003). This node handles all sensory I/O—voice in, voice out, and fast routing decisions.
- **Tier-1 (`maynard-Z170N-Gaming-5`):** Bare-metal `llama-server` on port 8080 serving `qwen2.5-coder-7b`. No Docker—direct CUDA access to the GTX 1080 Ti for maximum token throughput on tactical/coding tasks.
- **Tier-2 (`agx-orin`):** Runs `llama-server.service` on port 8080 with `Qwen4-35B-A3B-UD-IQ4_XS` (a 35B MoE model split across 2 GGUF shards). Also hosts the vision model (8082) and RAG embedding service (8002). The 30 GB unified memory accommodates the large model.
- **Control Plane (`ai-master`):** Runs the Python/FastAPI orchestrator, tool registry, and harness. No GPU, no model weights—pure routing and state management.

---

## Deployment & Wiring

### Infrastructure-as-Code

All nodes are registered in `~/homelab-iac/inventory.json` and described in `profile_infra.yaml`. The profile tracks three state layers per node:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

Ansible playbooks in `~/homelab-iac` provision services declaratively. Each worker's `llama-server` runs as a systemd unit (`llama-server.service`, state: enabled).

### Request Flow

1. User input arrives at the orchestrator on `ai-master`.
2. The router model on `orin-nano:8085` classifies intent.
3. Simple queries route to `maynard-Z170N-Gaming-5:8080` (fast coder).
4. Complex planning escalates to `agx-orin:8080` (35B strategist).
5. Voice requests hit `orin-nano:8001` (STT) → orchestrator → `orin-nano:8880` (TTS).
6. RAG retrieval queries `agx-orin:8002` for semantic context.

### Storage & Networking Directives

- **Local databases** (PostgreSQL/Immich, SQLite metadata) stay on local USB SSDs attached to family-pi nodes.
- **Bulk media** (photos, videos, drive files, cluster artifacts) stored on SeaweedFS S3/Filer endpoint.
- **Worker Pis boot via PXE** from `pihole` (port 8081) with no SD cards required.
- **VLAN toggle** on the Goalake core switch remains OFF—all cluster nodes communicate freely at Layer 2.

### Recent Enhancements

- **4-Zone KV Cache Architecture** — the orchestrator now manages thread lifecycle with context-aware tool gating, improving multi-turn conversation quality.
- **Tool Parse Error Cap** — consecutive tool parse/lint errors are capped at 2 retries before escalation, preventing runaway loops.
- **Wiki Guard Linting** — centralized path/Markdown linting with defensive JSON parsing and error recovery ensures documentation integrity.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:08 AM EST.*
