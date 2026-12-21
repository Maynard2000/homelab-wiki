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

All model paths, host addresses, and service URLs are centralized in `config.py` with `.env` overrides. Key variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file declares each node's **defined** roles, services, and hardware specs alongside **detected** (machine-observed) state. Drift is computed by comparing defined vs. detected — currently all three GPU nodes report `drift: none`.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | ARM (Orin NX) | 15.3 GB | Orin nvgpu |
| `agx-orin` (`192.168.1.42`) | ARM (AGX Orin) | 30 GB | Orin nvgpu |

### Auxiliary Services on `orin-nano`

Beyond Tier-0 inference, `orin-nano` hosts several supporting services:

- **[STT](/glossary#stt)** (speech-to-text) on port 8001
- **[TTS](/glossary#tts)** (text-to-speech) on port 8880
- **Mapper** (network topology) on port 8003
- **Wiki** (OtterWiki) hosted on `orin-nano`

## Deployment & Wiring

### Ports & systemd Units

Each inference node runs `llama-server` as a systemd unit on port **8080**. The full service map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N` | llama-server | 8080 | (inventory-defined) |
| `orin-nano` | router | 8085 | (router endpoint) |

All services are declared `state: enabled` in `profile_infra.yaml`, meaning they start on boot via systemd.

### Request Flow

1. A prompt arrives at the `lab-runner` control plane on `ai-master`.
2. `capability_gate.py` evaluates complexity — simple queries stay on Tier-0 (`orin-nano:8085`).
3. `router_triage.py` classifies the task: coding tasks escalate to Tier-1 (`z170n.home:8080`), strategic/deep tasks escalate to Tier-2 (`agx-orin.home:8080`).
4. `history_budget.py` trims conversation context to fit the target tier's context window.
5. For knowledge-grounded responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) and injects retrieved chunks into the prompt.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (machine-discovered state, refreshed by discovery probes) and `profile_infra.yaml` (operator-authored intent). The `lab-runner` tools reference both via `RUNNER_DIR / "inventory.json"` and `IAC_DIR / "profile_infra.yaml"`. The wiki planner (`_wiki_planner.py`) watches these files alongside `config.py` and `router_triage.py` to detect configuration drift and trigger documentation updates.

### Environment Overrides

All connection strings use environment variables with sensible defaults, loaded from a `.env` file in the `lab-runner` base directory. This allows per-deployment customization without code changes — critical since hostnames resolve via `.home` mDNS and IPs are stable but environment-dependent.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **AGX Orin** | NVIDIA Jetson AGX Orin — a developer kit with 30 GB unified memory and an ARM GPU, used here as the Tier-2 deep strategist. |
| **Or

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:07 PM EST.*
