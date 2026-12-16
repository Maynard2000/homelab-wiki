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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root via `python-dotenv`. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference URL |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference URL |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The detected state currently shows `agx-orin` as **unreachable** with drift present — a known issue flagged for remediation.

`maynard-Z170N-Gaming-5` is fully aligned: defined and detected states both confirm `tier-1-fast-tactician` with `qwen2.5-coder-7b` loaded on port 8080. Zero drift.

The `inventory.json` file serves as the machine-observed source of truth, refreshed by discovery. It records hostname, IP, hardware specs, OS, Docker availability, and last-seen timestamps for every node. `profile_infra.yaml` references it via `${INVENTORY.<node>.<field>}` interpolation.

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |

All inference backends expose an OpenAI-compatible `/v1/chat/completions` API. The control plane on `ai-master` calls these endpoints directly via HTTP — no message queue or broker sits in the request path.

### Systemd & Init

All three GPU nodes use **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `agx-orin` node runs Ubuntu 22.04.5 LTS (aarch64), `orin-nano` runs the same, and `maynard-Z170N-Gaming-5` runs Ubuntu 26.04.1 LTS (x86_64). The control plane host `ai-master` also runs Ubuntu 26.04.1 LTS with systemd.

### Playbooks & IaC

The `homelab-iac` repository contains `profile_infra.yaml` as the authoritative intent document. It uses a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Drift is computed by comparing `defined` vs. `detected`. When drift is `present`, the node needs reconciliation — typically via an Ansible playbook or manual intervention. The `lab-runner` tooling (`_wiki_planner.py`, `live_util_probe.py`) can probe live node state and feed results back into the detected layer.

### Request Flow

1. A prompt arrives at the control plane on `ai-master`.
2. `capability_gate.py` assesses complexity. Simple queries stay at Tier-0 (`orin-nano:8085`).
3. `router_triage.py` classifies the task — coding tasks escalate to Tier-1 (`z170n.home:8080`), deep reasoning to Tier-2 (`agx-orin.home:8080`).
4. `history_budget.py` trims context to fit the target model's window.
5. If RAG context is needed, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) and injects retrieved chunks into the prompt.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:17 PM EST.*
