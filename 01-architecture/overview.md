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

| Variable | Default / Value | Purpose |
|----------|----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). The `inventory.json` is the machine-observed source of truth for IPs, hardware specs, and online status.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference backends (each with `id` and `url`), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | systemd |
| `orin-nano` | STT (speech-to-text) | 8001 | systemd |
| `orin-nano` | TTS (text-to-speech) | 8880 | systemd |
| `orin-nano` | mapper | 8003 | systemd |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | systemd |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |

All inference backends expose an OpenAI-compatible `/v1/chat/completions` API. The `lab-runner` control plane on `ai-master` calls these endpoints directly via HTTP — no message queue or broker is needed.

### Systemd & Drift Detection

Each GPU node runs its inference server as a **systemd service** (`llama-server.service`). The `profile_infra.yaml` tracks three states per node:

- **Defined**: operator-authored intent (what *should* be running).
- **Detected**: machine-observed reality (what *is* running).
- **Future**: planned work, excluded from drift calculations.

When `defined` ≠ `detected`, drift is flagged. For example, `agx-orin` currently shows drift: it is defined as `active` but detected as `unreachable` (last seen 2026-12-11). The `maynard-Z170N` node shows zero drift — defined and detected both report `active` with `qwen2.5-coder-7b` loaded on port 8080.

### Playbooks & IaC

The `homelab-iac` repository contains `profile_infra.yaml` (node roles and service definitions) and `inventory.json` (auto-discovered hardware state). The `lab-runner` reads both to build its routing table. The `_wiki_planner.py` tool watches key files (`config.py`, `profile_infra.yaml`, `profile_user.yaml`) and triggers RAG queries to keep documentation in sync with infrastructure changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **IaC** | Infrastructure as Code — declaring server configs in version-controlled files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt before inference. |
| **STT** | Speech-to-Text — converting audio input into transcribed text. |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text. |
| **Drift** | A mismatch between the *defined* (desired) state and the *detected* (actual) state of a node or service. |
| **Control Plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request — it does not run inference itself. |
| **Asymmetric** | Each tier runs a different model size matched to its hardware, rather than identical replicas. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:26 PM EST.*
