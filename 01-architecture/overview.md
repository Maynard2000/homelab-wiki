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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory. Environment variables (loaded from `.env`) override defaults, making the system portable across environments.

### Key Configuration Variables

| Variable | Default Value | Purpose |
|----------|--------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home:8080/v1` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** state (operator intent) versus **detected** state (machine-observed reality). Drift between the two triggers alerts. Each node's `roles.defined` and `roles.detected` must match — currently all three GPU nodes show `drift: none`.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | ARM (Orin NX) | 15.3 GB | Orin nvgpu |
| `agx-orin` (`192.168.1.42`) | ARM (AGX Orin) | 30 GB | Orin nvgpu |

### Auxiliary Services

Beyond inference, `orin-nano` hosts additional services:

- **STT** (speech-to-text) on port `8001`
- **TTS** (text-to-speech) on port `8880`
- **Mapper** on port `8003`
- **Router** on port `8085`

The `agx-orin` node additionally runs **Qdrant** (vector DB, port `6333`) and **raphael-rag** (retrieval API, port `8002`), forming the RAG pipeline that feeds context into Tier-2 inference.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| Qdrant | `agx-orin` | 6333 | `qdrant.service` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | `llama-server.service` |
| Router (Tier-0) | `orin-nano` | 8085 | — |
| STT | `orin-nano` | 8001 | — |
| TTS | `orin-nano` | 8880 | — |

All services on `agx-orin` are managed via **systemd** units with `state: enabled`, ensuring they survive reboots. The `maynard-Z170N-Gaming-5` node also uses systemd for its `llama-server.service`.

### Request Flow

1. A request arrives at the `lab-runner` control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the request alone.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected tier receives a properly-sized prompt.
5. For knowledge-grounded responses, `raphael-rag` queries Qdrant and injects retrieved chunks into the prompt before dispatch.

### Infrastructure as Code

The `homelab-iac` repository maintains `profile_infra.yaml` with a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

The `inventory.json` file is the source of truth for node addresses, OS versions, and hardware specs. It's updated via automated discovery (last snapshot: `2026-12-21T02:35:44Z`). The `profile_infra.yaml` references inventory values via `${INVENTORY.*}` variable interpolation, keeping a single source of truth.

### Extensibility

The `get

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:21 PM EST.*
