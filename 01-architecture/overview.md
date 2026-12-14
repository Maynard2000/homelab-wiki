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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key environment variables and their defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` JSON environment variable, accepting a list of objects with `id` and `url` keys.

Infrastructure state is declared in `profile_infra.yaml`, which tracks each node's **defined** roles (operator intent), **detected** roles (machine-observed reality), and **future** planned roles. Drift is calculated by comparing defined vs. detected. For example, `agx-orin` currently shows drift: its defined status is `active` but detected status is `unreachable`.

## Deployment & Wiring

### Service Ports

Each GPU node runs a `llama-server` systemd unit on port **8080** (the standard llama.cpp HTTP server). Additional services are layered on top:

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

### Systemd & Init

All three GPU nodes use **systemd** as their init system. The `profile_infra.yaml` declares service states as `enabled`, meaning they start on boot. The `agx-orin` node's services (`qdrant.service`, `raphael-rag.service`, `llama-server.service`) are all defined as enabled.

### Node Registration & Drift

`profile_infra.yaml` tracks registration status per node:

- `maynard-Z170N-Gaming-5`: registered, no drift — detected model matches defined (`qwen2.5-coder-7b` on `:8080`).
- `orin-nano`: registered, active.
- `agx-orin`: **not registered**, drift present — defined as active but detected as unreachable. Its loaded model is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on `:8080`.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If not, `router_triage.py` classifies complexity and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint via the URLs in `config.py`.
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`:6333`) for relevant context before inference.

### Network Topology

All nodes communicate over the `192.168.1.0/24` LAN. Hostnames resolve via `pihole` (`192.168.1.2`) acting as DNS. FQDNs follow the pattern `<hostname>.home` (e.g., `agx-orin.home`, `orin-nano.home`, `z170n.home`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|------|---------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response, grounding the LLM in real data. |
| **TTLA** | Three-Letter Acronym — shorthand like RAG, DNS, STT. |
| **STT** | Speech-to-Text — converting audio to written text (service on `orin-nano:8001`). |
| **TTS** | Text-to-Speech — converting text to spoken audio (service on `orin-nano:888

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:41 AM EST.*
