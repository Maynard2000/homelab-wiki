# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** designed to deliver AI capabilities across heterogeneous hardware — from NVIDIA Jetson modules to a discrete-GPU desktop. The core design principle is **VRAM isolation**: each tier runs a model sized to its hardware's memory envelope, and a **control plane** (the `lab-runner`) routes requests to the appropriate tier based on task complexity.

| Tier | Role | Model | Hardware |
|------|------|-------|----------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.116`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.103`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.128`) |

The architecture is **asymmetric** because no single node can serve all workloads. The Jetson AGX Orin (30 GB unified memory) handles the largest model, the GTX 1080 Ti desktop handles mid-range coding tasks, and the Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

The control plane — `lab-runner` — sits logically on `ai-master` (`192.168.1.102`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333, also on `agx-orin`).

## Configuration & Components

### Inference Backends

Each tier runs a `llama-server` instance exposing an OpenAI-compatible API on port **8080**. Model identifiers are set in `config.py`:

| Node | Model Identifier | Port |
|------|------------------|------|
| `orin-nano` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | 8080 |
| `maynard-Z170N-Gaming-5` | qwen2.5-coder-7b | 8080 |
| `agx-orin` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | 8080 |

The Tier-2 model on `agx-orin` is a **Mixture-of-Experts** (MoE) variant — `Qwen4-35B-A3B` — meaning it has 35B total parameters but only ~3B active per token, keeping inference tractable on unified memory.

### Control Plane URLs

The `lab-runner` resolves backends via environment variables in `config.py`:

| Variable | Target | Purpose |
|----------|--------|---------|
| `ROUTER_URL` | `orin-nano:8085` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `maynard:8080` | Tier-1 coding endpoint |
| `ORIN_LLM_URL` | `agx-orin:8080` | Tier-2 deep reasoning |
| `RAG_URL` | `agx-orin:8002` | RAG retrieval API |
| `VISION_URL` | `agx-orin:8082` | Vision model (future) |

### Supporting Services

Beyond inference, the architecture includes:

- **Speech-to-Text** (`STT_URL`): `orin-nano` port 8001 — audio transcription.
- **Text-to-Speech** (`TTS_URL`): `orin-nano` port 8880 — voice synthesis.
- **Mapper** (`MAPPER_URL`): `orin-nano` port 8003 — network topology mapping.
- **Wiki** (`WIKI_HOST`): hosted on `orin-nano` — homelab documentation.

### Infrastructure-as-Code

The `profile_infra.yaml` file declares each node's roles, services, and expected state. Roles are tracked in three states:

- **defined**: operator-authored intent (authoritative).
- **detected**: machine-observed reality (read-only, refreshed by discovery).
- **future**: planned work (excluded from drift calculations).

All three inference nodes currently show **zero drift** — defined state matches detected state.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard` | llama-server | 8080 | `llama-server.service` |
| `orin-nano` | router/triage | 8085 | — |

All services run under **systemd** on their respective nodes. The `profile_infra.yaml` declares each unit as `enabled`, and detection confirms all are `running`.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` | ARM (Jetson Orin NX) | 15.3 GB | Orin (nvgpu) |
| `agx-orin` | ARM (Jetson AGX Orin) | 30 GB | Orin (nvgpu) |

### Request Flow

1. A request arrives at the `lab-runner` control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the target model's context isn't exceeded.
5. For knowledge-grounded tasks, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) for relevant chunks before inference.
6. The selected `llama-server` instance processes the request and returns the response.

### Future Expansion

The `profile_infra.yaml` declares future roles not yet active:

- `agx-orin`: **vision-inference** and **ml-offload** (vision model on port 8082, on-demand).
- `maynard`: **code-scout** role.

These are tracked in the `future` state and excluded from drift calculations until deployed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU. In Jetson devices, CPU and GPU share unified memory instead. |
| **MoE** | Mixture-of-Experts —

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:07 AM EST.*
