# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** designed to deliver AI capabilities across heterogeneous hardware — from NVIDIA Jetson modules to a discrete-GPU desktop. The core design principle is **VRAM isolation**: each tier runs a model sized to its hardware's memory envelope, and a **control plane** (the `lab-runner`) routes requests to the appropriate tier based on task complexity.

| Tier | Role | Model | Hardware |
|------|------|-------|----------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.116`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.103`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.128`) |

The architecture is **asymmetric** because no single node can serve all workloads. The Jetson AGX Orin (30 GB unified memory) handles the largest model, the GTX 1080 Ti desktop handles mid-range coding tasks, and the Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

The control plane — `lab-runner` — sits logically on `ai-master` (`192.168.1.102`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333, also on `agx-orin`).

## Configuration & Components

### Inference Backends

Each tier runs a `llama-server` instance (from the llama.cpp project) serving a GGUF-quantized model:

| Node | Port | Model File | systemd Unit |
|------|------|-----------|--------------|
| `orin-nano` | 8085 | Qwen2.5-3B-Instruct-Q4_K_M.gguf | llama-server |
| `maynard-Z170N-Gaming-5` | 8080 | qwen2.5-coder-7b | llama-server |
| `agx-orin` | 8080 | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | llama-server |

All three backends expose an OpenAI-compatible `/v1/chat/completions` endpoint. The `config.py` module centralizes their URLs:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1` (Tier-0)
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1` (Tier-1)
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1` (Tier-2)

### Control Plane Modules

The `lab-runner` package contains the routing logic:

- **`router_triage.py`** — classifies prompt complexity and selects the target tier.
- **`capability_gate.py`** — short-circuits simple queries at Tier-0 to avoid unnecessary escalation.
- **`history_budget.py`** — allocates context window tokens proportionally so that multi-turn conversations don't overflow smaller models.
- **`runner.py`** / **`web.py`** — the main entry points; `runner.py` handles CLI invocations, `web.py` exposes a local API.

### Supporting Services

| Service | Host | Port | Purpose |
|---------|------|------|---------|
| raphael-rag | `agx-orin` | 8002 | RAG retrieval API |
| qdrant | `agx-orin` | 6333 | Vector database |
| STT | `orin-nano` | 8001 | Speech-to-text |
| TTS | `orin-nano` | 8880 | Text-to-speech |
| mapper | `orin-nano` | 8003 | Network/service mapper |

### Infrastructure-as-Code

`profile_infra.yaml` declares each node's roles, services, and expected state. The `defined` vs `detected` vs `future` state semantics allow drift detection: if a service is defined but not detected, the system flags it. For example, `agx-orin` has a future role of `vision-inference` on a dedicated port, not yet deployed.

## Deployment & Wiring

### Ports & Network Map

All inference traffic stays on the `192.168.1.0/24` LAN. Key port assignments:

| Port | Service | Node |
|------|---------|------|
| 8080 | llama-server (Tier-1 or Tier-2) | `maynard` / `agx-orin` |
| 8085 | llama-server (Tier-0) | `orin-nano` |
| 8002 | raphael-rag | `agx-orin` |
| 6333 | Qdrant | `agx-orin` |
| 8001 | STT | `orin-nano` |
| 8880 | TTS | `orin-nano` |

### systemd Units

Each inference backend runs as a systemd service (`llama-server.service`). The `profile_infra.yaml` declares these units with `state: enabled`, meaning they start on boot. The `agx-orin` also runs `qdrant.service` and `raphael-rag.service` as persistent units.

### Playbooks & Automation

The `homelab-iac` repository contains Ansible playbooks and the `lab-runner` tooling. The `_wiki_planner.py` module references key files that drive deployment:

- `inventory.json` — machine-readable node registry (hostname, IP, hardware specs, status).
- `profile_infra.yaml` — declarative intent for each node's roles and services.
- `config.py` — runtime configuration consumed by `lab-runner` at execution time.

The `lab-runner` itself is invoked from `ai-master` and reaches out to each tier via HTTP. No GPU is required on `ai-master` — it performs only routing, gating, and context management in CPU-bound Python.

### Model Loading

The `profile_infra.yaml` tracks `loaded_models` per node, confirming which GGUF file is currently resident in VRAM. For `agx-orin`, this is the multi-part `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (a 2-shard quantized model). For `maynard-Z170N-Gaming-5`, it's `qwen2.5-coder-7b`. This live tracking enables drift detection if a model is swapped or fails to load.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp. |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:41 AM EST.*
