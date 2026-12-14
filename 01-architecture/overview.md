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
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

Infrastructure intent is declared in `profile_infra.yaml`, which references `inventory.json` for live node data. The profile tracks three state dimensions per node: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is computed by comparing defined vs. detected states.

### Node Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | none |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin nvgpu |
| `maynard-Z170N` (`192.168.1.40`) | Intel i7-6700K | 15.1 GB | GTX 1080 Ti |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin nvgpu |

## Deployment & Wiring

### Ports & Services

Each GPU node runs `llama-server` as a systemd unit. The control plane and RAG stack add further services:

| Host | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

All inference endpoints expose an OpenAI-compatible `/v1/chat/completions` API, allowing `lab-runner` to treat each tier uniformly via the `openai` Python client.

### Systemd & Playbooks

Inference servers run as **systemd services** on their respective nodes. The `profile_infra.yaml` declares each service with `state: enabled`, ensuring they start on boot. The `lab-runner` itself is deployed via Ansible playbooks from the `homelab-iac` repository (`~/homelab-iac`), which also manages inventory synchronization.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` assesses complexity — simple queries stay on Tier-0 (`orin-nano`).
3. `router_triage.py` classifies the task (coding, reasoning, general) and selects the appropriate backend URL from `config.py`.
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. If retrieval is needed, `raphael-rag` on `agx-orin` queries Qdrant (port 6333) and injects relevant chunks into the prompt.
6. The selected tier's `llama-server` generates the response, which streams back through `lab-runner` to the caller.

### Drift Detection

`profile_infra.yaml` currently reports **drift: present** on `agx-orin` — its detected status is `unreachable` while defined status is `active`. The loaded model on `agx-orin` is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080. Tier-1 (`maynard-Z170N`) shows **drift: none** with `qwen2.5-coder-7b` actively loaded.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:22 PM EST.*
