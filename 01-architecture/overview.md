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

All model paths, host addresses, and port assignments are centralized in `config.py` (with a `.env` file for secrets and overrides). Key variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` GGUF | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

Infrastructure state is declared in `profile_infra.yaml`, which tracks each node's **defined** (operator intent), **detected** (machine-observed), and **future** (planned) roles and services. Drift is computed by comparing defined vs. detected states. The `inventory.json` file provides the authoritative IP-to-hostname mapping and hardware specs refreshed by discovery.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin nvgpu |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin nvgpu |

## Deployment & Wiring

### Ports & Services

Each inference node runs `llama-server` as a systemd unit. The control plane on `ai-master` reaches them over the LAN:

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| qdrant | `agx-orin` | 6333 | `qdrant.service` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | `llama-server.service` |
| Router (Tier-0) | `orin-nano` | 8085 | — |
| STT | `orin-nano` | 8001 | — |
| TTS | `orin-nano` | 8880 | — |
| Mapper | `orin-nano` | 8003 | — |

All services on `agx-orin` are declared `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. The Tier-1 node (`maynard-Z170N-Gaming-5`) runs bare-metal (no Docker), while `agx-orin` and `orin-nano` both have Docker available.

### Systemd & Playbooks

Each `llama-server` instance is managed by a dedicated systemd unit. The model loaded is verified via the `loaded_models` field in `profile_infra.yaml`:

- `agx-orin` → `:8080` → `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `maynard-Z170N-Gaming-5` → `:8080` → `qwen2.5-coder-7b`

The `lab-runner` control plane on `ai-master` uses `config.py` environment variables to resolve endpoints at runtime. The `.env` file allows per-deployment overrides without touching code. SSH access between nodes uses a shared key (`SSH_KEY_PATH`) and the `SSH_USER` variable (defaults to the current user or `ubuntu`).

### Request Flow

1. A prompt arrives at the control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it alone.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected tier doesn't overflow its VRAM.
5. The RAG pipeline (`raphael-rag` → Qdrant) injects relevant documents before inference.
6. The response streams back through the control plane to the caller.

### Drift Detection

`profile_infra.yaml` maintains a three-state model per node: **defined** (what the operator wants), **detected** (what's actually running), and **future** (planned additions like vision-inference on `agx-orin`). Drift is `none` when defined matches detected. This lets the operator spot misconfigurations without manual diffing.

## Learning Corner

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:33 AM EST.*
