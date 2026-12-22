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

All model paths, host addresses, and port assignments are centralized in `config.py` with environment-variable overrides via `.env`. The key configuration constants are:

| Variable | Default Value | Purpose |
|----------|--------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** roles, services, and hardware specs alongside **detected** (machine-observed) state. Drift is calculated by comparing defined vs. detected — currently all three AI nodes report `drift: none`.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | ARM (Orin NX) | 15.3 GB | Orin (nvgpu) |
| `agx-orin` (`192.168.1.42`) | ARM (AGX Orin) | 30 GB | Orin (nvgpu) |

### Auxiliary Services on `orin-nano`

Beyond Tier-0 inference, `orin-nano` hosts several supporting services:

- **[STT](/glossary#stt)** (speech-to-text) on port 8001
- **[TTS](/glossary#tts)** (text-to-speech) on port 8880
- **Mapper** on port 8003
- **Router** on port 8085

### Auxiliary Services on `agx-orin`

- **Qdrant** vector store on port 6333 (`qdrant.service`)
- **Raphael-RAG** retrieval API on port 8002 (`raphael-rag.service`)
- **llama-server** (Tier-2 inference) on port 8080 (`llama-server.service`)

## Deployment & Wiring

### Inference Servers

Each GPU node runs `llama-server` as a systemd unit. The model is loaded at boot and exposed on port 8080 via an OpenAI-compatible API (`/v1/chat/completions`).

- **`agx-orin`**: `llama-server.service` loads `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (multi-part GGUF). Confirmed running on port 8080.
- **`maynard-Z170N-Gaming-5`**: `llama-server` serves `qwen2.5-coder-7b` on port 8080. No Docker — bare-metal inference.
- **`orin-nano`**: `llama-server` serves `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port 8085 (router endpoint).

### Control Plane (`lab-runner`)

`lab-runner` lives on `ai-master` and uses `config.py` to resolve all backend URLs. The routing flow is:

1. Incoming request hits `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the request.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window tokens proportionally.
5. If RAG context is needed, `lab-runner` queries `RAG_URL` (port 8002 on `agx-orin`), which in turn queries Qdrant (port 6333).

### Infrastructure as Code

The `homelab-iac` repository maintains `profile_infra.yaml` and `inventory.json`. The inventory is refreshed by discovery and tracks hostname, IP, OS, hardware, GPU, Docker availability, and online/offline status. The `profile_infra.yaml` uses `${INVENTORY.*}` variable interpolation to avoid hardcoding IPs. Playbooks and Ansible roles in `homelab-iac` manage service deployment, systemd unit files, and model file placement across nodes.

### Port Map

| Service | Host | Port |
|---------|------|------|
| Tier-0 router | `orin-nano` | 8085 |
| Tier-1 inference | `maynard-Z170N-Gaming-5` | 8080 |
| Tier-2 inference | `agx-orin` | 8080 |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:48 AM EST.*
