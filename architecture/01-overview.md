# Homelab Goals & 3-Tier Architecture — Deep Dive

## Overview

**Raphael** is a self-hosted, multi-tier AI homelab assistant and Infrastructure-as-Code orchestrator. Rather than running a single monolithic LLM on one machine, Raphael separates control-plane orchestration, sensory/memory I/O, fast tactical execution, and deep architectural reasoning across dedicated local hardware nodes. The entire stack runs 100% locally on the LAN and over Tailscale HTTPS—no cloud dependencies for inference, transcription, or semantic search.

The architecture promotes five core principles:

- **Zero memory & bandwidth contention** — heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same RAM or GPU memory.
- **Clean control plane** — the orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management; never heavy model weights or vector databases.
- **Reproducible IaC** — all worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution.
- **Right-sized inference speed vs. depth** — everyday queries execute at high token rates on dedicated discrete VRAM, while complex planning escalates to a 35B reasoning model.
- **Local-first privacy & resilience** — voice transcription, speech synthesis, semantic RAG search, and LLM inference all remain on-premises.

---

## Node Roles & Hardware Topology

| Node | Hardware | Role |
|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T, 15 GB RAM | Control Plane |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, 15.3 GB | Tier-0: Sensory & Memory |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti | Tier-1: Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, 30 GB | Tier-2: Deep Strategist |
| `pihole` (`192.168.1.2`) | Pi 4B, 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | Pi 4B, 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | Pi 4B, 7.6 GB | Utility / Edge |
| `pi4-worker-01` (`192.168.1.196`) | Pi 4B, 3.7 GB | Worker |

---

## Service & Port Map

### Tier-0 — `orin-nano` (`192.168.1.116`)

The sensory and memory I/O hub. Runs lightweight, latency-sensitive services:

- **Router LLM** — `:8085/v1` — `qwen2.5-3b-router` for fast intent classification and pass-1 reasoning
- **STT (Speech-to-Text)** — `:8001/v1/audio/transcriptions` — voice transcription endpoint
- **TTS (Text-to-Speech)** — `:8880/v1/audio/speech` — speech synthesis endpoint
- **Mapper** — `:8003` — semantic mapping / embedding service

### Tier-1 — `maynard-Z170N-Gaming-5` (`192.168.1.103`)

Fast tactical inference on discrete GPU VRAM:

- **llama-server** — `:8080/v1` — currently serving `qwen2.5-coder-7b` (detected), provisioned for `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` with 24 576-token context window
- CUDA architecture `61` (Pascal), built from source via `homelab-iac/playbooks/z170n.yml`

### Tier-2 — `agx-orin` (`192.168.1.128`)

Deep architectural reasoning and edge AI:

- **llama-server** — `:8080/v1` — serving `Qwen4-35B-A3B-UD-IQ4_XS` (multi-part GGUF)
- **Vision** — `:8082/v1/chat/completions` — vision inference endpoint
- **RAG** — `:8002` — semantic retrieval / vector search service

### Control Plane — `ai-master` (`192.168.1.102`)

- **Orchestrator** — Python/FastAPI application using `config.py` to route requests across tiers
- **4-Zone KV Cache Architecture** — manages thread lifecycle and context-aware tool gating
- **Harness** — caps consecutive tool parse/lint errors at 2 retries for resilience
- **Wiki Guard** (`_wiki_guard`) — centralized path/Markdown linting with defensive JSON parsing and error recovery

---

## How It's Wired Together

### Configuration Flow

All endpoint URLs are defined in `config.py` and resolved from environment variables (`.env`), with sensible defaults pointing to the canonical IPs:

| Service | Default URL |
|:---|:---|
| Router | `http://192.168.1.116:8085/v1` |
| Tier-2 LLM | `http://192.168.1.128:8080/v1` |
| Tier-1 LLM | `http://192.168.1.103:8080/v1` |
| STT | `http://192.168.1.116:8001` |
| TTS | `http://192.168.1.116:8880` |
| RAG | `http://192.168.1.128:8002` |
| Vision | `http://192.168.1.128:8082` |
| Mapper | `http://192.168.1.116:8003` |

### Request Lifecycle

1. **User query** arrives at the orchestrator on `ai-master`.
2. **Router** (`orin-nano:8085`) classifies intent — simple queries stay on Tier-1, complex planning escalates to Tier-2.
3. **Tier-1** (`z170n:8080`) handles fast tactical execution (code generation, tool calls).
4. **Tier-2** (`agx-orin:8080`) handles deep reasoning, architecture decisions, and multi-step planning.
5. **RAG** (`agx-orin:8002`) provides semantic search over indexed knowledge.
6. **Voice I/O** routes through `orin-nano` for STT/TTS when audio is involved.

### Provisioning

All worker nodes are provisioned via **Ansible playbooks** in `~/homelab-iac`. The `z170n.yml` playbook, for example, installs build dependencies, compiles `llama.cpp` with CUDA 61 support, downloads the model GGUF, and configures a `systemd` unit. Each node runs `systemd` (or `openrc` on Alpine-based Pi nodes) and is tracked in `inventory.json` with hardware specs, OS details, and last-seen timestamps. The `profile_infra.yaml` file maintains a declarative

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:02 AM EST.*
