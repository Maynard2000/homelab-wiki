# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids VRAM contention and lets each node specialize.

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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`. This file loads environment variables from a `.env` file and exposes them as Python constants. Key configuration entries:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `z170n.home` | Tier-1 inference |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `inventory.json` file provides machine-observed reality — hostname, IP, hardware specs, OS, and online status — refreshed by discovery.

An extension mechanism exists via `get_extra_llm_nodes()` in `config.py`, which reads the `EXTRA_LLM_NODES` environment variable (a JSON array of `{id, url}` objects) to register additional inference backends beyond the three core tiers.

## Deployment & Wiring

### Ports & Services

Each GPU node runs `llama-server` on port **8080** as a systemd unit. The full service map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | (router service) |
| `orin-nano` | STT | 8001 | (speech-to-text) |
| `orin-nano` | TTS | 8880 | (text-to-speech) |
| `orin-nano` | mapper | 8003 | (network mapper) |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

All inference endpoints expose an OpenAI-compatible `/v1/chat/completions` API, allowing `lab-runner` to treat each tier uniformly via the standard client interface.

### Systemd & Drift Detection

Services are managed via **systemd** on all Ubuntu-based nodes (`ai-master`, `maynard-Z170N-Gaming-5`, `orin-nano`, `agx-orin`). The `profile_infra.yaml` tracks three states per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work, excluded from drift calculations.

When `defined` and `detected` diverge, drift is flagged. For example, `agx-orin` currently shows `drift: present` because its detected status is `unreachable` while its defined status is `active`. The `maynard-Z170N-Gaming-5` shows `drift: none` — its detected state matches defined intent perfectly.

### Playbooks & IaC

The `homelab-iac` repository at `~/homelab-iac` contains `profile_infra.yaml` and `inventory.json` as the source of truth. The `lab-runner` codebase references these via `RUNNER_DIR` and `IAC_DIR` paths. The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `profile_user.yaml`) and triggers RAG queries to keep documentation in sync with infrastructure changes.

### Network Topology

All nodes communicate over the `192.168.1.0/24` LAN. DNS resolution uses `.home` FQDNs served by Pi-hole (`192.168.1.2`). The control plane on `ai-master` reaches each tier via these FQDNs (`agx-orin.home`, `orin-nano.home`, `z170n.home`), configured as defaults in `config.py`. SSH access uses a configurable `SSH_USER` and key path, enabling remote management and health probes across the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **IaC** | Infrastructure as Code — declaring server configs in version-controlled files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:43 PM EST.*
