# Homelab Goals & 3-Tier Architecture — Deep Dive

## Overview

**Raphael** is a self-hosted, asymmetric, 3-tier AI homelab assistant and Infrastructure-as-Code orchestrator. Rather than running a single monolithic LLM on one machine, Raphael separates **control-plane orchestration**, **sensory/memory I/O**, **fast tactical execution**, and **deep architectural reasoning** across dedicated local hardware nodes. The entire stack runs 100% locally on the LAN and over Tailscale HTTPS—no cloud dependencies for inference, transcription, or semantic search.

The architecture promotes five core principles:

- **Zero memory & bandwidth contention** — heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same RAM or GPU memory.
- **Clean control plane** — the orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management; never heavy model weights or vector databases.
- **Reproducible IaC** — all worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution.
- **Right-sized inference speed vs. depth** — everyday queries execute at high token rates on dedicated discrete VRAM, while complex planning escalates to a 35B reasoning model.
- **Local-first privacy & resilience** — voice transcription, speech synthesis, semantic RAG search, and LLM inference all remain on-premises.

---

## Node Roles & Hardware Topology

| Node (`hostname` (`IP`)) | Hardware | RAM | Role |
|:---|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T, no GPU | 15 GB | Control Plane |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, Orin GPU | 15.3 GB | Tier-0: Sensory & Memory |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti | 15.1 GB | Tier-1: Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, Orin GPU | 30 GB | Tier-2: Deep Strategist |
| `pihole` (`192.168.1.2`) | Raspberry Pi 4, no GPU | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | Raspberry Pi 4, no GPU | 3.7 GB | Isolated Testing |
| `appliance` (`192.168.1.167`) | Raspberry Pi 4, no GPU | 7.6 GB | Utility / Edge |
| `worker-01` (`192.168.1.196`) | Raspberry Pi 4, no GPU | 3.7 GB | General Worker |

---

## The Three Inference Tiers

### Tier-0 — Sensory & Memory (`orin-nano`)

The Orin Nano handles all **non-LLM I/O**: speech-to-text (STT), text-to-speech (TTS), semantic search embeddings, wiki mapping, and the router/triage layer.

| Service | Port | Purpose |
|:---|:---|:---|
| STT (Whisper) | `8001` | Voice transcription |
| RAG / Mapper | `8003` | Wiki mapping & embeddings |
| TTS | `8880` | Speech synthesis |
| Router/Triage | `8085` | Capability gate & request routing |
| LLM (Qwen2.5-3B) | `8080` | Lightweight local inference |

**Model:** `Qwen2.5-3B-Instruct-Q4_K_M.gguf` — a small, fast model used for quick classification and triage, not deep reasoning.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

The GTX 1080 Ti provides dedicated discrete VRAM for **high-speed code generation and tactical queries**. This node runs bare-metal (no Docker) to minimize overhead.

- **Service:** `llama-server` on port `8080`
- **Model:** `qwen2.5-coder-7b` — optimized for code completion and short tactical reasoning
- **Role:** `tier-1-fast-tactician`, `bare-metal-inference`

### Tier-2 — Deep Strategist (`agx-orin`)

The AGX Orin's 30 GB unified memory hosts the **largest reasoning model** for complex planning, architecture decisions, and multi-step problem solving.

| Service | Port | Purpose |
|:---|:---|:---|
| Qdrant (vector DB) | `6333` | Semantic search storage |
| Raphael-RAG | `8002` | RAG retrieval API |
| llama-server | `8080` | Deep reasoning inference |

**Model:** `Qwen4-35B-A3B-UD-IQ4_XS` (Mixture-of-Experts, 35B total / 3B active) — a large MoE model that delivers deep reasoning while keeping active compute manageable on edge hardware.

---

## Control Plane (`ai-master`)

The `ai-master` node runs **no GPU and no heavy models**. It hosts:

- **Raphael runner** — the Python/FastAPI orchestrator that receives user requests, routes them through the capability gate, and dispatches to the appropriate tier.
- **4-Phase State Machine** — every request flows through `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, ensuring tool safety and deterministic execution.
- **Tool registry & watchdog** — manages mutating vs. read-only tools, with 2-stage stall abort and ticket deduplication.
- **Wiki planner & RAG sync** — incremental `sync_rag` pushes document changes to Qdrant on every commit; deleted paths are propagated to keep the vector store consistent.

---

## Data Flow & Wiring

1. **User request** arrives at `ai-master` (FastAPI on port `8080`).
2. **Router/Triage** (`orin-nano:8085`) classifies the request — simple queries go to Tier-1, complex planning escalates to Tier-2.
3. **RAG lookup** hits `agx-orin:8002` (Raphael-RAG) which queries Qdrant (`agx-orin:6333`) for relevant context.
4. **Inference** executes on the appropriate tier's `llama-server:8080`.
5. **Voice I/O** (if applicable) routes through `orin-nano` STT (`:8001`) and TTS (`:8880`).
6. **State updates** flow back to `ai-master` for logging, ticket creation, and wiki curation.

All inter-node communication uses HTTP over the LAN (`192.168.1.0/24`). SSH keys are managed via `SSH_KEY_PATH` for Ansible provisioning.

---

## Deployment & IaC

- **Ansible playbooks** live in `~/homelab-iac` and are declaratively structured in `profile_infra.yaml`.
- **State semantics** distinguish between `defined` (operator intent), `detected` (machine-observed reality), and `future` (planned work excluded from drift calculations).
- **Drift detection** compares defined vs. detected states — currently all nodes report `drift: none`.
- **Systemd units** manage services on Ubuntu nodes; Alpine nodes use `openrc`.
- **Docker** is enabled on `ai-master`, `orin-n

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:39 PM EST.*
