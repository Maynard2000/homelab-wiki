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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file. Key configuration entries:

| Config Key | Value / Default | Purpose |
|------------|-----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 LLM endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file declares each node's **defined roles** and **services**, enabling drift detection between intent and reality. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080.

`maynard-Z170N-Gaming-5` is defined with role `tier-1-fast-tactician` and `bare-metal-inference` (no Docker), running `qwen2.5-coder-7b` on port 8080. Its detected state matches defined state — zero drift.

The `config.py` also supports **extra LLM nodes** via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic scaling without code changes.

## Deployment & Wiring

### Ports & Services

Each tier node exposes a `llama-server` instance. The control plane and supporting services use distinct ports:

| Host | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8080 | systemd |
| `orin-nano` | Router | 8085 | systemd |
| `orin-nano` | STT (speech-to-text) | 8001 | systemd |
| `orin-nano` | TTS (text-to-speech) | 8880 | systemd |
| `orin-nano` | Mapper | 8003 | systemd |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | systemd |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant (vector DB) | 6333 | `qdrant.service` |

All services are managed via **systemd** units. The `profile_infra.yaml` tracks each service's state (`enabled`/`running`) and enables drift detection — if a service is defined but not detected, or vice versa, the discrepancy is flagged.

### Request Flow

1. A request arrives at the `lab-runner` control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the request.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space across the conversation history.
5. The RAG pipeline (`raphael-rag` on `agx-orin:8002`) retrieves relevant documents from Qdrant (`agx-orin:6333`) to augment the prompt.
6. The selected tier's `llama-server` generates the response.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T | 15 GB | none |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `maynard-Z170N` (`192.168.1.40`) | i7-6700K | 15.1 GB | GTX 1080 Ti |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

Note: `agx-orin` is currently **offline** (last seen 2026-12-11). The `profile_infra.yaml` confirms drift: defined state is `active`, detected state is `unreachable`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — dedicated memory on a GPU. The architecture isolates models

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:18 PM EST.*
