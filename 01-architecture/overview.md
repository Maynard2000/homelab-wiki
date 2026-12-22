# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory, with environment overrides loaded from a `.env` file. The key configuration variables are:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's roles, services, and hardware specs using a three-state model: **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned work excluded from drift calculations). This lets the system detect configuration drift between what you intend and what's actually running.

Each inference node runs `llama-server` as a systemd service. The detected state in `profile_infra.yaml` confirms all three tiers are active with their expected models loaded:

- `agx-orin` → `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080
- `maynard-Z170N-Gaming-5` → `qwen2.5-coder-7b` on port 8080
- `orin-nano` → Qwen2.5-3B-Instruct on port 8085 (router)

The `orin-nano` node also hosts auxiliary services: speech-to-text (STT) on port 8001, text-to-speech (TTS) on port 8880, and the wiki mapper on port 8003. The `agx-orin` node additionally runs Qdrant (port 6333) and `raphael-rag` (port 8002) for retrieval-augmented generation.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints, each with an `id` and `url`, parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without config changes.

## Deployment & Wiring

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` (`192.168.1.41`) | 8085 | Tier-0 router (Qwen2.5-3B) |
| `orin-nano` (`192.168.1.41`) | 8001 | STT (speech-to-text) |
| `orin-nano` (`192.168.1.41`) | 8880 | TTS (text-to-speech) |
| `orin-nano` (`192.168.1.41`) | 8003 | Wiki mapper |
| `maynard-Z170N` (`192.168.1.40`) | 8080 | Tier-1 inference (Coder-7B) |
| `agx-orin` (`192.168.1.42`) | 8080 | Tier-2 inference (Qwen4-35B) |
| `agx-orin` (`192.168.1.42`) | 6333 | Qdrant vector store |
| `agx-orin` (`192.168.1.42`) | 8002 | `raphael-rag` API |
| `ai-master` (`192.168.1.20`) | 8081 | PXE HTTP (lab-runner) |

### Systemd Services

All inference nodes use **systemd** as their init system. Each `llama-server` instance runs as a dedicated systemd unit (`llama-server.service`). The `raphael-rag` and `qdrant` services on `agx-orin` also run as systemd units (`raphael-rag.service`, `qdrant.service`), both marked `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state.

### Request Flow

1. A request arrives at the `lab-runner` control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the request.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected tier doesn't overflow its VRAM budget.
5. The request is dispatched to the appropriate `llama-server` endpoint via the URLs defined in `config.py`.
6. For knowledge-intensive prompts, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved context before inference.

### Infrastructure as

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:01 AM EST.*
