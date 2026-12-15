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
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The config also supports `EXTRA_LLM_NODES` — a JSON-encoded list of additional inference endpoints (each requiring `id` and `url` keys) — parsed by `get_extra_llm_nodes()`. This allows dynamic scaling without code changes.

### Infrastructure Profile (`profile_infra.yaml`)

The `homelab-iac` repo maintains a declarative profile for each AI node. It tracks three state dimensions:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Each node entry specifies its `roles.defined` (e.g., `tier-2-deep-strategist`, `tier-1-fast-tactician`), hardware specs pulled from `inventory.json` via variable interpolation (`${INVENTORY.agx-orin.ram_gb}`), and a `services` list with port, systemd unit name, and desired state.

### Node Inventory

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T | 15 GB | none |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K | 15.1 GB | GTX 1080 Ti |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

## Deployment & Wiring

### Ports & Services

Each inference node runs `llama-server` as a systemd service. The full service map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | — |

All inference endpoints expose an OpenAI-compatible `/v1/chat/completions` API, allowing `lab-runner` to treat them interchangeably via the `router_triage.py` dispatcher.

### Systemd & State

Services are managed via **systemd** on all three GPU nodes (Ubuntu 22.04/26.04). The `profile_infra.yaml` declares each service's desired `state: enabled`. Drift detection compares defined state against detected state — for example, `agx-orin` currently shows `drift: present` (status defined as `active` but detected as `unreachable`), while `maynard-Z170N-Gaming-5` shows `drift: none`.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` assesses complexity.
3. `router_triage.py` selects the appropriate tier endpoint.
4. `history_budget.py` trims context to fit the target model's window.
5. The request is forwarded to the chosen `llama-server` (or RAG-augmented via `raphael-rag` → Qdrant).
6. The response returns through `lab-runner` to the caller.

### Playbooks & IaC

The `homelab-iac` repo (at `~/homelab-iac`) contains `profile_infra.yaml` and `inventory.json` as the source of truth. The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `profile_user.yaml`) and triggers documentation updates when changes are detected, keeping wiki pages in sync with live infrastructure state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:16 PM EST.*
