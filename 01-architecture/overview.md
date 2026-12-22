# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson [AGX Orin](/glossary#agx-orin) (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson [Orin NX](/glossary#orin-nx) handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory, with environment-specific overrides loaded from a `.env` file. Key configuration variables:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** roles, services, and hardware specs alongside **detected** (machine-observed) state. Drift is tracked as the delta between these two views. All three GPU nodes currently show `drift: none`, meaning defined intent matches detected reality.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | ARM (Orin NX) | 15.3 GB | Orin (nvgpu) |
| `agx-orin` (`192.168.1.42`) | ARM (AGX Orin) | 30 GB | Orin (nvgpu) |

### Auxiliary Services on `orin-nano`

Beyond Tier-0 inference, `orin-nano` hosts several supporting services:

- **STT** (speech-to-text) on port `8001`
- **TTS** (text-to-speech) on port `8880`
- **Mapper** on port `8003`
- **Router** on port `8085`

### Auxiliary Services on `agx-orin`

- **Qdrant** vector store on port `6333` (systemd unit: `qdrant.service`)
- **Raphael-RAG** on port `8002` (systemd unit: `raphael-rag.service`)
- **llama-server** on port `8080` (systemd unit: `llama-server.service`)

## Deployment & Wiring

### Ports & Endpoints

All inference backends expose an OpenAI-compatible `/v1/chat/completions` API via `llama-server`. The control plane on `ai-master` reaches each tier by hostname:

| Service | Host | Port | Unit |
|---------|------|------|------|
| Tier-0 router | `orin-nano` | 8085 | — |
| Tier-1 inference | `z170n.home` | 8080 | `llama-server.service` |
| Tier-2 inference | `agx-orin` | 8080 | `llama-server.service` |
| RAG retrieval | `agx-orin` | 8002 | `raphael-rag.service` |
| Qdrant vectors | `agx-orin` | 6333 | `qdrant.service` |

### Systemd Units

Each GPU node runs its inference server as a systemd service. The `profile_infra.yaml` declares these units with `state: enabled`, ensuring they start on boot. The `agx-orin` node additionally runs `qdrant.service` and `raphael-rag.service` as persistent units.

### Model Loading

The `profile_infra.yaml` status block confirms loaded models at detection time:

- `agx-orin` → `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on `:8080`
- `maynard-Z170N-Gaming-5` → `qwen2.5-coder-7b` on `:8080`

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it alone.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected model's context isn't truncated.
5. The RAG pipeline (`raphael-rag` → Qdrant) may inject retrieved context before dispatch.
6. The final prompt is sent to the chosen `llama-server` endpoint.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:45 AM EST.*
