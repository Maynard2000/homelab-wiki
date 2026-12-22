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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory. Environment variables are loaded from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

Infrastructure state is declared in `profile_infra.yaml`, which tracks each node's **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned) roles and services. Drift is calculated by comparing defined vs. detected states. The `inventory.json` file provides the authoritative IP-to-hostname mapping and hardware specs for every node.

### Node Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | Intel i7-6700K | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

### Auxiliary Services

Beyond inference, `orin-nano` hosts additional services:

- **[STT](/glossary#stt)** (speech-to-text) on port 8001
- **[TTS](/glossary#tts)** (text-to-speech) on port 8880
- **Mapper** (network topology) on port 8003
- **Wiki** (OtterWiki) hosted on `orin-nano`

The `agx-orin` node also has a planned **vision model** service (port 8082) for future multimodal inference.

## Deployment & Wiring

### Ports & Service Map

| Host | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |

All inference nodes run `llama-server` as a **systemd** unit. On `agx-orin`, the loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (a two-part GGUF split). On `maynard-Z170N-Gaming-5`, the detected model is `qwen2.5-coder-7b`.

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 suffices.
3. `router_triage.py` classifies the prompt and selects the target tier.
4. `history_budget.py` allocates context tokens within the target model's window.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. If retrieval is needed, `raphael-rag` queries Qdrant on `agx-orin` and injects context.

### Infrastructure as Code

The `homelab-iac` repository contains `profile_infra.yaml` and `inventory.json`. Ansible playbooks reference these files to provision services, manage systemd units, and detect drift. The `lab-runner` watches `config.py`, `profile_infra.yaml`, and `profile_user.yaml` for changes, triggering re-evaluation of routing logic.

### Environment & Secrets

SSH access between nodes uses a key-based auth configured via `SSH_KEY_PATH`. The `SSH_USER` defaults to the current system user. All sensitive values are injected through `.env` and never committed to git.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:48 AM EST.*
