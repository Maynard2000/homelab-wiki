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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the repo root via `python-dotenv`. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status currently shows `unreachable` (drift: present). `maynard-Z170N-Gaming-5` is fully aligned — defined and detected both show `tier-1-fast-tactician` with `qwen2.5-coder-7b` loaded on port 8080.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference backends (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

### Service Ports

Each GPU node runs `llama-server` as a systemd unit. The port map across the three tiers:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | `llama-server.service` |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |

All inference services are declared `enabled` in `profile_infra.yaml`. The Tier-2 model is a two-part GGUF (`00001-of-00002`), split to fit within the AGX Orin's 30 GB unified memory budget alongside the OS and Qdrant.

### Control Plane on ai-master

`ai-master` (`192.168.1.20`) runs no GPU workloads. It hosts the `lab-runner` Python application, which imports `config.py` to resolve all upstream URLs. The runner's core modules — `runner.py`, `web.py`, `capability_gate.py`, `router_triage.py`, `history_budget.py` — form the request pipeline:

1. Incoming prompt hits `web.py` (HTTP entry point).
2. `capability_gate.py` assesses complexity.
3. `router_triage.py` selects the target tier and forwards to the appropriate `llama-server` endpoint.
4. `history_budget.py` trims context to fit the target model's window.

### Infrastructure as Code

The `homelab-iac` repo maintains `inventory.json` (auto-discovered node state) and `profile_infra.yaml` (operator-defined intent). The wiki planner (`_wiki_planner.py`) watches key files like `config.py`, `profile_infra.yaml`, and `profile_user.yaml` for changes, triggering RAG queries to keep documentation in sync. Drift detection compares `defined` vs. `detected` states — currently `agx-orin` shows drift (defined: active, detected: unreachable), while `maynard-Z170N-Gaming-5` and `orin-nano` show no drift.

### Network Topology

All nodes communicate over the `192.168.1.0/24` LAN. Hostname resolution uses `.home` FQDNs (e.g., `orin-nano.home`, `agx-orin.home`, `z170n.home`). SSH access is configured via `SSH_USER` and `SSH_KEY_PATH` in `config.py`. The PXE boot service runs on `ai-master` at port 8081 for node provisioning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized LLM weights, used by `llama.cpp` and `llama-server`. |
| **Q4_K_M / IQ4_XS** |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:36 PM EST.*
