# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` dicts, allowing dynamic expansion beyond the three fixed tiers.

The infrastructure profile (`profile_infra.yaml`) declares each node's **defined roles**, **detected state**, and **future plans**. For example, `agx-orin` is defined as `tier-2-deep-strategist` and `edge-ai-worker`, with future roles `vision-inference` and `ml-offload`. Drift detection compares defined vs. detected state — currently `agx-orin` shows drift (defined: active, detected: unreachable).

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

## Deployment & Wiring

### Ports & Services

Each tier node runs a `llama-server` systemd unit on port **8080** (Tier-1 and Tier-2). The Tier-0 node (`orin-nano`) additionally exposes:

| Service | Port | Unit |
|---------|------|------|
| Router (Tier-0 LLM) | 8085 | — |
| STT (speech-to-text) | 8001 | — |
| TTS (text-to-speech) | 8880 | — |
| Mapper | 8003 | — |

On `agx-orin` (Tier-2):

| Service | Port | Unit |
|---------|------|------|
| llama-server | 8080 | `llama-server.service` |
| raphael-rag | 8002 | `raphael-rag.service` |
| Qdrant | 6333 | `qdrant.service` |

All three services on `agx-orin` are defined as `enabled` in `profile_infra.yaml`.

### Systemd & Init

All AI nodes use **systemd** as their init system. The `llama-server.service` units load GGUF models at boot. The Tier-2 model is a multi-part quantized file (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`), indicating a split-GGUF approach for fitting the 35B MoE model within the 30 GB envelope.

### Playbooks & IaC

The `homelab-iac` repository maintains `inventory.json` (machine-observed node state) and `profile_infra.yaml` (operator-defined intent). The wiki planner (`_wiki_planner.py`) watches key files — `config.py`, `router_triage.py`, `profile_infra.yaml` — and triggers RAG queries to keep documentation in sync with infrastructure changes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized large language models, optimized for CPU/GPU hybrid inference with llama.cpp. |
| **MoE** | Mixture of Experts — a model architecture where only a subset of parameters ("experts") activate per token, allowing large total parameter counts with lower active compute. |
| **IaC** | Infrastructure as Code — managing server configs declaratively in version-controlled files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground LLM responses in factual context. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — audio transcription and synthesis services exposed as API endpoints. |
| **Drift** | The difference between *defined* (intended) infrastructure state and *detected* (actual) state — signals misconfiguration or

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:54 AM EST.*
