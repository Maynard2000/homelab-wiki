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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key environment variables and their defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `config.py` also supports `EXTRA_LLM_NODES` — a JSON-encoded list of additional inference backends (each requiring `id` and `url` keys) — parsed by `get_extra_llm_nodes()`. This allows dynamic scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which references `inventory.json` as its source of truth. The profile uses a three-state model: **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned work). Drift is calculated by comparing defined vs. detected states.

## Node Roles & Services

Each GPU node runs `llama-server` as a systemd service. The full service map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | (router service) |
| `orin-nano` | STT | 8001 | (speech-to-text) |
| `orin-nano` | TTS | 8880 | (text-to-speech) |
| `orin-nano` | mapper | 8003 | (network mapper) |
| `maynard-Z170N` | llama-server | 8080 | (llama-server) |

The `orin-nano` node doubles as the **auxiliary services hub**, hosting speech-to-text, text-to-speech, the network mapper, and the Tier-0 router alongside its inference workload.

## Deployment & Wiring

### Systemd & Init

All three GPU nodes use **systemd** as their init system. The `agx-orin` and `orin-nano` run Ubuntu 22.04.5 LTS (aarch64); `maynard-Z170N-Gaming-5` runs Ubuntu 26.04.1 LTS (x86_64). Docker is enabled on both Jetsons but disabled on the Z170N desktop, which runs bare-metal inference.

### Network Topology

All nodes communicate over the `192.168.1.0/24` LAN. Hostname resolution uses `.home` FQDNs (e.g., `agx-orin.home`, `orin-nano.home`, `z170n.home`), backed by Pi-hole DNS at `192.168.1.2`. The control plane on `ai-master` reaches each tier via these FQDNs, configured in `config.py`.

### Infrastructure as Code

The `homelab-iac` repository contains:

- **`inventory.json`**: auto-discovered node metadata (hostname, IP, hardware, OS, status, last-seen timestamp).
- **`profile_infra.yaml`**: operator-declared roles, services, and expected state per node.
- **`lab-runner/config.py`**: runtime configuration for the control plane.

The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers RAG queries to keep documentation in sync with infrastructure changes.

### Current Drift

Per `profile_infra.yaml`, `agx-orin` shows **drift: present** — its defined state is `active` but detected state is `unreachable` (last seen 2026-12-11). The other two GPU nodes (`orin-nano`, `maynard-Z170N-Gaming-5`) report **drift: none** with active status and correct models loaded.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt context before the LLM generates a response. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `agx-orin.home`). |
| **IaC** | Infrastructure as Code — managing server configuration through declarative files in version control rather than manual setup. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:07 AM EST.*
