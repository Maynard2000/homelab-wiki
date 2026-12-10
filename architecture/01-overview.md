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

| Node | Hardware | RAM | Role |
|:---|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T, no GPU | 15 GB | Control Plane |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, Orin GPU | 15.3 GB | Tier-0: Sensory & Memory |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti | 15.1 GB | Tier-1: Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, Orin GPU | 30 GB | Tier-2: Deep Strategist |
| `pihole` (`192.168.1.2`) | RPi 4B v1.1, no GPU | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | RPi 4B v1.5, no GPU | 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | RPi 4B v1.5, no GPU | 7.6 GB | Edge Appliance |
| `worker-01` (`192.168.1.196`) | RPi 4B v1.1, no GPU | 3.7 GB | Edge Worker |

> **Note:** `worker-01` was renamed from `pi4-worker-01` (commit `da25942`) to decouple node identity from hardware model, per architectural directive DIR-003.

---

## Tier Breakdown & Services

### Tier-0 — Sensory & Memory (`orin-nano`)

Handles real-time I/O: speech-to-text, text-to-speech, semantic RAG search, and the orchestrator router.

- **STT** — `:8001/v1/audio/transcriptions` (Whisper-based)
- **TTS** — `:8880/v1/audio/speech`
- **Mapper** — `:8003` (semantic chunking/embedding)
- **Router** — `:8085/v1` (orchestrator entry point)

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

Runs a fast coding model for everyday queries and code generation.

- **llama-server** — `:8080`, model: `qwen2.5-coder-7b`
- Bare-metal inference (no Docker); systemd-managed

### Tier-2 — Deep Strategist (`agx-orin`)

Hosts the large reasoning model and vector database for complex planning and RAG retrieval.

- **llama-server** — `:8080`, model: `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF)
- **Qdrant** — `:6333` (vector store, `qdrant.service`)
- **Raphael-RAG** — `:8002` (retrieval-augmented generation API, `raphael-rag.service`)
- **Vision model** — planned on `:8082` (future, on-demand)

### Control Plane (`ai-master`)

Lightweight FastAPI orchestrator. Routes requests to the correct tier, manages tool registries, and maintains state. No model weights stored locally.

---

## Recent Additions (from Git)

| Feature | Commit | Summary |
|:---|:---|:---|
| Ticket RCA Engine | `faf02b0` | Autonomous root-cause service ticket engine + homepage Mailbox tab |
| Hang Watchdog | `5bd72a6` | 180s background watchdog wired into task heartbeats |
| `inspect_docker` tool | `5bb0354` | Verified read-only Docker inspection; `create_tool` routed to `agx-orin` |
| Grounded RCA | `98577ca` | Ticket RCA investigator grounded in cluster profile + registered tools |

---

## Deployment & Wiring

All worker services are provisioned via **Ansible playbooks** in `~/homelab-iac`. The `profile_infra.yaml` file declares each node's roles, services, ports, and systemd units in a three-state model:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

Drift is reported per-node; currently all registered nodes show **drift: none**.

The control plane's `config.py` wires everything together via environment variables, pointing `ROUTER_URL` to `orin-nano:8085`, `ORIN_LLM_URL` to `agx-orin:8080`, `Z170N_LLM_URL` to `maynard:8080`, and `RAG_URL` to `agx-orin:8002`. SSH access uses `~/.ssh/id_ed25519` with a configurable user. PXE boot serving runs locally on `ai-master:8081` for diskless node provisioning.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:47 AM EST.*
