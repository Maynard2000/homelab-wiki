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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key environment variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model ID |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080. The `maynard-Z170N-Gaming-5` node reports zero drift — its detected state matches defined intent exactly.

Additional services on the edge nodes include:

- **STT** (speech-to-text): port 8001 on `orin-nano`
- **TTS** (text-to-speech): port 8880 on `orin-nano`
- **Mapper**: port 8003 on `orin-nano`
- **Vision**: port 8082 on `agx-orin` (future/on-demand)

The `inventory.json` file serves as the single source of truth for node metadata (hostname, IP, hardware specs, MAC, status). It is consumed by `profile_infra.yaml` via `${INVENTORY.<node>.<field>}` variable interpolation.

## Deployment & Wiring

### Ports & Services

| Node | Port | Service | Unit |
|------|------|---------|------|
| `agx-orin` | 6333 | Qdrant vector DB | `qdrant.service` |
| `agx-orin` | 8002 | raphael-rag | `raphael-rag.service` |
| `agx-orin` | 8080 | llama-server (Tier-2) | `llama-server.service` |
| `orin-nano` | 8085 | Router (Tier-0) | — |
| `orin-nano` | 8001 | STT | — |
| `orin-nano` | 8880 | TTS | — |
| `orin-nano` | 8003 | Mapper | — |
| `maynard-Z170N` | 8080 | llama-server (Tier-1) | `llama-server.service` |

All inference backends use **llama-server** (llama.cpp's HTTP server) exposing an OpenAI-compatible `/v1/chat/completions` API. The Tier-2 model is split across two GGUF shards (`00001-of-00002`), requiring both files at `/opt/models/UD-IQ4_XS/` on `agx-orin`.

### Systemd & Init

All three GPU nodes run **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `ai-master` control plane also uses systemd. Infrastructure nodes (`infra-pi-01`, `appliance`) run Alpine with **OpenRC** and are not part of the inference chain.

### Drift Detection

The `profile_infra.yaml` tracks three states per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Currently, `agx-orin` shows drift (`defined: active`, `detected: unreachable`) — it was last seen online on 2026-12-11. The `maynard-Z170N-Gaming-5` and `orin-nano` nodes report no drift.

### Playbooks & IaC

The `homelab-iac` repository holds `profile_infra.yaml` and `inventory.json`. The `lab-runner` directory contains the control-plane Python modules (`capability_gate.py`, `router_triage.py`, `history_budget.py`, `runner.py`, `web.py`) and tooling (`_wiki_planner.py`, `curate_wiki.py`). The wiki planner uses RAG queries against these source files to generate and maintain documentation pages, watching for changes in `config.py`, `profile_infra.yaml`, and `inventory.json` to trigger regeneration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format, supports quantization and memory-mapped loading. |
| **llama-server** | The HTTP

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:09 PM EST.*
