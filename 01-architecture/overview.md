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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory. Environment variables are loaded from a `.env` file via `python-dotenv`. Key configuration entries:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `…/Qwen4-35B-A3B-UD-IQ4_XS-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home:8080/v1` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The infrastructure profile (`profile_infra.yaml`) declares each node's roles, services, and hardware specs. It uses a **defined vs. detected** state model: `defined` represents operator-authored intent (authoritative), while `detected` reflects machine-observed reality refreshed by discovery. Drift is flagged when these diverge.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | ARM (Orin NX) | 15.3 GB | Orin (nvgpu) |
| `agx-orin` (`192.168.1.42`) | ARM (AGX Orin) | 30 GB | Orin (nvgpu) |

### Auxiliary Services

Beyond inference, `orin-nano` hosts several supporting services:

- **Speech-to-text** ([STT](/glossary#stt)) on port 8001
- **Text-to-speech** ([TTS](/glossary#tts)) on port 8880
- **Mapper** (network topology) on port 8003
- **Wiki** (OtterWiki) hosted on `orin-nano`

The `config.py` also supports dynamic node discovery via `EXTRA_LLM_NODES` — a JSON-encoded environment variable that allows adding additional inference endpoints at runtime without code changes.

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
| `orin-nano` | Mapper | 8003 | — |

All inference servers run as **systemd services** (`llama-server.service`) on their respective nodes. The `profile_infra.yaml` confirms all three tiers are in `enabled` state with `active` status and zero drift between defined and detected configurations.

### Request Flow

1. A prompt arrives at the control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the request.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space before dispatching to the target `llama-server` endpoint.
5. For knowledge-grounded responses, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved context.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (machine registry with IPs, hardware specs, and last-seen timestamps) and `profile_infra.yaml` (service definitions and role assignments). Ansible playbooks reference these files for configuration management. The `lab-runner` tools directory includes `_wiki_planner.py` which watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers documentation updates when changes are detected.

### SSH & Remote Access

Remote node access uses SSH key-based authentication configured via `SSH_USER` and `SSH_KEY_PATH` in `config.py`. Hostnames resolve via `.home` mDNS suffixes (e.g., `agx-orin.home`, `orin-nano.home`, `z170n.home`), eliminating the

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:33 PM EST.*
