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

All model paths, host addresses, and service URLs are centralized in `config.py` with `.env` overrides. Key environment variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file declares each node's **defined** roles, services, and hardware specs alongside **detected** (machine-observed) state. Drift between defined and detected is tracked — currently all three GPU nodes report `drift: none`.

### Hardware Inventory (GPU Nodes)

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin Dev Kit | 30 GB | Orin (nvgpu) |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX Eng Ref | 15.3 GB | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K desktop | 15.1 GB | GTX 1080 Ti |
| `ai-master` (`192.168.1.20`) | i5-8500T | 15 GB | none |

### Auxiliary Services on `orin-nano`

Beyond Tier-0 inference, `orin-nano` hosts several auxiliary endpoints:

- **STT** (speech-to-text) on port `8001`
- **TTS** (text-to-speech) on port `8880`
- **Mapper** on port `8003`
- **Router** on port `8085`

### Auxiliary Services on `agx-orin`

- **Qdrant** vector store on port `6333` (`qdrant.service`)
- **Raphael-RAG** retrieval API on port `8002` (`raphael-rag.service`)
- **llama-server** inference on port `8080` (`llama-server.service`)

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| qdrant | `agx-orin` | 6333 | `qdrant.service` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | (inventory ref) |
| Router (Tier-0) | `orin-nano` | 8085 | — |
| STT | `orin-nano` | 8001 | — |
| TTS | `orin-nano` | 8880 | — |

All GPU nodes run **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. The `ai-master` control plane connects to each tier via HTTP using the URLs defined in `config.py`.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it alone.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. For knowledge-augmented responses, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved context.

### Infrastructure as Code

The `homelab-iac` repository maintains `profile_infra.yaml` and `inventory.json`. The inventory is refreshed by discovery (last snapshot: `2026-12-21T02:35:44Z`). State semantics follow a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Future roles planned for `agx-orin` include `vision-inference` and `ml-offload`. The `maynard-Z170N-Gaming-5` has a future role of `code-scout`.

### Model Loading Confirmation

Detected loaded models match defined intent:

- `agx-orin` → `Qwen4-35B-A3B-

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:46 PM EST.*
