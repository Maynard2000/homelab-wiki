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
|----------|-----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

The `profile_infra.yaml` in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status currently shows `unreachable` (drift: present). `maynard-Z170N-Gaming-5` is fully aligned (drift: none) with `qwen2.5-coder-7b` loaded on port 8080.

Additional services on the edge nodes include:

- **STT** (speech-to-text) on `orin-nano` port 8001
- **TTS** (text-to-speech) on `orin-nano` port 8880
- **Mapper** on `orin-nano` port 8003
- **Vision** endpoint on `agx-orin` port 8082 (future: `vision-inference`)

The `inventory.json` is the authoritative hardware registry, refreshed by discovery. It records hostname, IP, OS, architecture, RAM, GPU, Docker availability, and last-seen timestamps for every node.

## Deployment & Wiring

Each inference tier runs `llama-server` as a **systemd** service:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `orin-nano` | router | 8085 | (router service) |

All three GPU nodes use `systemd` as their init system. The `ai-master` control plane also runs under systemd. SSH access uses a configured `SSH_USER` and `SSH_KEY_PATH` from `.env`.

The `lab-runner` toolset includes `runner.py` (main entry), `web.py` (web interface), and `sync_rag` for keeping the Qdrant vector store current. The wiki planner (`_wiki_planner.py`) watches config files and triggers RAG queries to keep documentation in sync with infrastructure changes.

**Drift detection** is built into `profile_infra.yaml`: the `defined` state represents operator-authored intent, while `detected` reflects machine-observed reality. When these diverge (e.g., `agx-orin` defined as active but detected as unreachable), the drift field flags it for remediation via Ansible playbooks in `homelab-iac`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights. |
| **GGUF** | A file format for storing quantized language models used by llama.cpp. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, trading slight accuracy for much smaller memory footprint. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 handles simple triage, Tier-1 mid-complexity tasks, Tier-2 deep reasoning. |
| **Control plane** | The orchestration layer (lab-runner) that decides which tier handles a request. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store before generating a response. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG. |
| **llama-server** | The HTTP server from llama.cpp that hosts and serves GGUF models via an OpenAI-compatible API. |
| **Drift** | A mismatch between defined (intended) state and detected (actual) state of a node. |
| **Unified memory** | Architecture where CPU and GPU share the same RAM pool (as on Jetson devices). |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — audio input/output AI services. |
| **systemd** | The default init system and service manager on most Linux distributions. |
| **Ansible playbook** | A declarative YAML script for automating configuration and deployment across nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:19 AM EST.*
