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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory. Environment variables are loaded from a `.env` file at the project root. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | Qwen4-35B-A3B GGUF path | Tier-2 model identifier |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | Qwen2.5-3B GGUF path | Tier-0 model identifier |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's roles, services, and hardware specs. It uses a three-state model: **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned work). Drift is calculated by comparing `defined` vs. `detected` states.

Each inference node runs `llama-server` as a systemd service. The AGX Orin serves the Qwen4-35B-A3B model as a sharded GGUF (`00001-of-00002`), indicating the model exceeds a single file's size limit and is split across two parts. The Orin NX also hosts auxiliary services: STT (speech-to-text) on port 8001, TTS (text-to-speech) on port 8880, and a mapper service on port 8003.

## Deployment & Wiring

### Port Map

| Host | Port | Service |
|------|------|---------|
| `agx-orin` | 8080 | llama-server (Tier-2) |
| `agx-orin` | 8002 | raphael-rag |
| `agx-orin` | 6333 | Qdrant vector DB |
| `maynard-Z170N-Gaming-5` | 8080 | llama-server (Tier-1) |
| `orin-nano` | 8085 | Router (Tier-0) |
| `orin-nano` | 8001 | STT service |
| `orin-nano` | 8880 | TTS service |
| `orin-nano` | 8003 | Mapper service |

### Systemd Units

All inference and [RAG](/06-learning/how-rag-works) services run as [systemd](/glossary#systemd) units on their respective nodes:

- **`llama-server.service`** — runs on `agx-orin` and `maynard-Z170N-Gaming-5`. Loads the GGUF model and exposes an OpenAI-compatible API on port 8080.
- **`raphael-rag.service`** — runs on `agx-orin`, port 8002. Handles embedding-based retrieval against Qdrant.
- **`qdrant.service`** — runs on `agx-orin`, port 6333. Vector database for RAG context storage.

All three units are declared `enabled` in `profile_infra.yaml` and confirmed `running` in detected state with zero drift.

### Node Inventory

| Node | IP | Hardware | RAM |
|------|----|----------|-----|
| `ai-master` | `192.168.1.20` | i5-8500T, no GPU | 15 GB |
| `maynard-Z170N-Gaming-5` | `192.168.1.40` | i7-6700K, GTX 1080 Ti | 15.1 GB |
| `orin-nano` | `192.168.1.41` | Jetson Orin NX | 15.3 GB |
| `agx-orin` | `192.168.1.42` | Jetson AGX Orin | 30 GB |

The `ai-master` node hosts `lab-runner` and has no GPU — it orchestrates but never runs inference. The `orin-nano` runs Ubuntu 22.04.5 LTS with Docker enabled; `agx-orin` runs the same OS with Docker. The `maynard-Z170N-Gaming-5` runs Ubuntu 26.04.1 LTS without Docker, serving as a bare-metal inference node.

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the prompt.
3. If escalation is needed, `router_triage.py` classifies complexity and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window tokens proportionally.
5. For knowledge-grounded prompts, `raphael-rag` on `agx-orin` retrieves relevant chunks from Qdrant before inference.
6. The selected tier's `llama-server` endpoint receives the final prompt and returns the completion.

The `config.py` also supports an `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects) for adding additional inference backends without

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:25 AM EST.*
