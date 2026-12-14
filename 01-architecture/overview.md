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
|----------|----------------|---------|
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model ID |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` dicts, allowing dynamic expansion beyond the three fixed tiers.

### Infrastructure Profile

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with future plans for `vision-inference` and `ml-offload`. Drift detection compares defined intent against detected reality — currently `agx-orin` shows drift (defined: active, detected: unreachable).

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX (aarch64) | 15.3 GB | Orin nvgpu |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin (aarch64) | 30 GB | Orin nvgpu |

## Deployment & Wiring

### Ports & Services

Each inference node runs `llama-server` as a systemd unit. The control plane and auxiliary services use distinct ports:

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| Qdrant vector DB | `agx-orin` | 6333 | `qdrant.service` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | `llama-server.service` |
| Router (Tier-0) | `orin-nano` | 8085 | — |
| STT | `orin-nano` | 8001 | — |
| TTS | `orin-nano` | 8880 | — |
| Mapper | `orin-nano` | 8003 | — |

All three GPU nodes use `systemd` for init. `ai-master` also runs systemd and hosts Docker for containerized workloads.

### Model Loading

- **Tier-2** (`agx-orin`): loads a multi-part GGUF (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`) from `/opt/models/UD-IQ4_XS/`. The 30 GB unified memory accommodates the full model.
- **Tier-1** (`maynard-Z170N-Gaming-5`): serves `qwen2.5-coder-7b` on port 8080. Detected state confirms active serving with no drift.
- **Tier-0** (`orin-nano`): serves `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from `/opt/models/`. Also hosts the router on port 8085.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If not, `router_triage.py` classifies complexity and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space proportionally.
5. For knowledge-augmented requests, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved chunks into the prompt before dispatch.

### Playbooks & IaC

The `homelab-iac` repository uses `profile_infra.yaml` as the authoritative intent file. The `inventory.json` (auto-refreshed by discovery) provides machine-observed reality. Drift calculations exclude `future` entries. The wiki planner (`_wiki_planner.py`)

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:50 PM EST.*
