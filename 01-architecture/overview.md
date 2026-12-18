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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default / Value | Purpose |
|----------|----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF model path |
| `ROUTER_URL` | `orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `inventory.json` provides machine-observed reality — hardware specs, OS, IP, and online status — refreshed by discovery probes.

### Service Topology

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

All inference backends expose an OpenAI-compatible `/v1/chat/completions` API, allowing `lab-runner` to treat them interchangeably via the `router_triage.py` dispatcher.

## Deployment & Wiring

### Systemd Services

Each GPU node runs its inference backend as a **systemd** unit. The `profile_infra.yaml` declares the expected state (`enabled`) for every service. Drift detection compares defined state against detected state — for instance, `agx-orin` currently shows `drift: present` because its status is `unreachable` (last seen offline on 2026-12-11), while `maynard-Z170N-Gaming-5` shows `drift: none` with `qwen2.5-coder-7b` actively loaded on port 8080.

### Network Wiring

The control plane on `ai-master` reaches each tier over the LAN:

1. **Tier-0 requests** hit `orin-nano.home:8085` first. The router triage logic classifies the prompt.
2. **Escalation to Tier-1** routes to `z170n.home:8080` for coding-heavy tasks.
3. **Escalation to Tier-2** routes to `agx-orin.home:8080` for deep reasoning.
4. **RAG augmentation** queries `agx-orin.home:8002`, which pulls from Qdrant on port 6333.

The `config.py` also supports a `VISION_URL` (`agx-orin.home:8082`) for future vision-model inference, and `EXTRA_LLM_NODES` accepts a JSON array of additional inference endpoints for horizontal scaling.

### Ansible & IaC

The `homelab-iac` repository uses `profile_infra.yaml` as the authoritative intent document. Ansible playbooks reference `inventory.json` for host targeting and `profile_infra.yaml` for role assignment. The `lab-runner` itself is deployed via playbooks that clone the runner directory, install dependencies from `requirements.txt`, and configure the `.env` file with node-specific overrides.

### Drift Management

The state semantics in `profile_infra.yaml` define three categories:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

When `agx-orin` goes offline, drift is flagged. Reconciliation requires either restoring the node or updating the defined state to reflect intentional decommissioning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip. Limited and separate from system RAM; the bottleneck that forces the 3-tier split. |
| **GGUF** | A file format for storing quantized (compressed) large language models, used by `llama.cpp` and `llama-server`. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:02 AM EST.*
