# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson [AGX Orin](/glossary#agx-orin) (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage & routing | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and service URLs are centralized in `config.py` and resolved via environment variables with sensible defaults. The key configuration constants:

| Variable | Default Value | Purpose |
|----------|--------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-...gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file declares each node's roles, services, and hardware specs using a three-state model: **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned work). Drift is calculated by comparing `defined` vs. `detected` states. Currently all three GPU nodes report `drift: none`, meaning declared intent matches running reality.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | ARM (Orin NX) | 15.3 GB | Orin (nvgpu) |
| `agx-orin` (`192.168.1.42`) | ARM (AGX Orin) | 30 GB | Orin (nvgpu) |

### Auxiliary Services on `orin-nano`

Beyond Tier-0 inference, `orin-nano` hosts several supporting services:

- **[STT](/glossary#stt)** (speech-to-text) on port 8001
- **[TTS](/glossary#tts)** (text-to-speech) on port 8880
- **Mapper** on port 8003
- **Router** on port 8085

### Auxiliary Services on `agx-orin`

- **Qdrant** vector store on port 6333 (`qdrant.service`)
- **Raphael-RAG** retrieval API on port 8002 (`raphael-rag.service`)
- **llama-server** inference on port 8080 (`llama-server.service`)

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| qdrant | `agx-orin` | 6333 | `qdrant.service` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | `llama-server.service` |
| Router (Tier-0) | `orin-nano` | 8085 | — |
| STT | `orin-nano` | 8001 | — |
| TTS | `orin-nano` | 8880 | — |

All inference services expose OpenAI-compatible `/v1/chat/completions` endpoints, allowing `lab-runner` to treat each tier uniformly via the standard API contract.

### Systemd & Service Management

All GPU nodes run **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `detected` state confirms all services are currently `running` with the expected models loaded:

- `agx-orin` → `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on `:8080`
- `maynard-Z170N-Gaming-5` → `qwen2.5-coder-7b` on `:8080`

### Control Plane Wiring

The `lab-runner` on `ai-master` connects to all tiers via HTTP. The `.env` file (loaded by `config.py`) provides runtime overrides. The `ROUTER_URL` points to `orin-nano:8085` for triage decisions, while `ORIN_LLM_URL` and `Z170N_LLM_URL` provide direct paths to Tier-2 and Tier-1 inference respectively. The `RAG_URL` connects to `agx-orin:8002` for retrieval-augmented generation context.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference backends, each with an `

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:23 AM EST.*
