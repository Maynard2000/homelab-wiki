# Homelab Goals & Architectural Philosophy

This page explains *why* the homelab is shaped the way it is — the design goals, the asymmetric three-tier inference stack, the memory/VRAM isolation model, the Git-first IaC discipline, and the storage/network invariants that keep the whole thing reproducible. Every claim below is traceable to `profile_user.yaml`, the `homelab-iac` README, or `lab-runner/config.py`.

---

## 1. What Raphael Is

Per the `homelab-iac` README, **Raphael** is a self-hosted, **asymmetric, 3-tier AI homelab assistant and Infrastructure-as-Code (IaC) orchestrator** modeled after the *Great Sage*.

The central design decision is stated plainly:

> Rather than running a single monolithic LLM on one machine, Raphael separates **control-plane orchestration**, **sensory/memory I/O**, **fast tactical execution**, and **deep architectural reasoning** across dedicated local hardware nodes.

That single sentence is the whole philosophy. Instead of one big box trying to do everything, four distinct jobs are given to four distinct machines, each sized for its job.

---

## 2. The Five Design Promotes

The README's "What This Architecture Promotes" section defines the goals the topology exists to satisfy:

| # | Goal | What it means in practice |
| :--- | :--- | :--- |
| 1 | **Zero Memory & Bandwidth Contention** | Heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same unified RAM or GPU memory bandwidth. |
| 2 | **Clean Control Plane (`ai-master`)** | The orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management — never heavy model weights or vector databases. |
| 3 | **Reproducible Infrastructure as Code** | All worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution. |
| 4 | **Right-Sized Inference Speed vs. Depth** | Everyday queries and tool loops execute at high token rates on dedicated discrete VRAM (`z170n`), while complex planning and multi-file code surgery escalate to a 32B reasoning model (`agx-orin`). |
| 5 | **Local-First Privacy & Resilience** | Voice transcription, Great Sage DSP speech synthesis, semantic RAG search, and LLM inference run 100% locally on the LAN and over Tailscale HTTPS. |

Goal #1 is the *physical* constraint; goals #2–#5 are the *architectural* consequences of respecting it.

---

## 3. The Asymmetric 3-Tier Inference Stack

### 3.1 Tier-0 — Sensory & Memory Hub (`orin-nano`)

Hardware: **NVIDIA Jetson Orin (16 GB Unified RAM, MAXN, NVMe)**.

Tier-0 owns everything that touches the outside world or long-term memory, and nothing that reasons:

- **STT (`:8001`)** — `faster-whisper` (`small.en`) with a homelab vocabulary prompt.
- **TTS (`:8880`)** — `Kokoro-82M` plus a fitted Great Sage crystalline stereo DSP.
- **RAG (`:8002` / `:6333`)** — `FastEmbed` (`BAAI/bge-small-en-v1.5`) + `Qdrant` vector DB on NVMe.

The NVMe placement matters: the vector database lives on flash-backed storage on the same node as the embedder, so retrieval does not require crossing to a GPU node.

### 3.2 Tier-1 — Fast Tactician (`z170n`)

Hardware: **Intel i7-6700K, NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s)**, hostname `maynard-Z170N-Gaming-5`.

- **`Qwen2.5-Coder-14B-Instruct` (`:8080`)** served by `llama-server` with `24,576` context and a `q8_0` KV cache.

Its documented jobs are rapid coding, tool-calling loops, log compression, and scouting code slices. The `~484 GB/s` figure is the point: this node exists because memory bandwidth — not parameter count — is what makes a tool-calling loop feel fast.

### 3.3 Tier-2 — Deep Strategist (`agx-orin`)

Hardware: **NVIDIA Jetson AGX Orin (32 GB Unified RAM)**.

- **`Qwen2.5-32B-Instruct` (`:8080`)** served by `llama-server` with `24,576` context, `q8_0` KV cache, Flash Attention, and `--parallel 1`.
- **Vision (`:8082`)** — on-demand `Qwen2.5-VL-7B` systemd socket.

Its documented jobs are complex architecture, root-cause diagnostics, and code surgery. Note `--parallel 1`: the 32B model is deliberately serialized, because throughput is not the goal — depth is. The vision model is a **systemd socket**, meaning it is started on demand rather than held resident, which keeps its weights out of RAM until something actually needs them.

### 3.4 The Control Plane (`ai-master`) — Not a Tier

`ai-master` is **Intel Core i5-8500T, 16 GB RAM** and runs:

- A custom Python + FastAPI/Uvicorn harness (`~/lab-runner/web.py` on `:8090`)
- The tool registry
- The Spatial Topology SVG
- Ansible execution

It is deliberately *not* an inference tier. It holds no model weights and no vector database.

### 3.5 Edge & Gateway

`pihole` and the worker Pis — **Raspberry Pi 4/5** (`pihole`, `appliance`, `pi4-worker-01`, optional `sandbox`) — provide Pi-hole DNS, the Caddy reverse proxy, the Tailscale Serve HTTPS gateway (trusted mobile PWA + microphone access), and lightweight edge workers.

### 3.6 Full Node Topology Table

| Tier / Role | Hostname | Hardware | Primary Responsibilities & Ports |
| :--- | :--- | :--- | :--- |
| **Control Plane** | `ai-master` | Intel Core i5-8500T, 16 GB RAM | Custom Python + FastAPI/Uvicorn harness (`~/lab-runner/web.py` on `:8090`), tool registry, Spatial Topology SVG, and Ansible execution. |
| **Tier-0: Sensory & Memory Hub** | `orin-nano` | NVIDIA Jetson Orin (16 GB Unified RAM, MAXN, NVMe) | **STT (`:8001`):** `faster-whisper` (`small.en`) with homelab vocabulary prompt.<br>**TTS (`:8880`):** `Kokoro-82M` + fitted Great Sage crystalline stereo DSP.<br>**RAG (`:8002` / `:6333`):** `FastEmbed` (`BAAI/bge-small-en-v1.5`) + `Qdrant` vector DB on NVMe. |
| **Tier-1: Fast Tactician** | `z170n` (`maynard-Z170N-Gaming-5`) | Intel i7-6700K, NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s) | **`Qwen2.5-Coder-14B-Instruct` (`:8080`):** `llama-server` (`24,576` ctx, `q8_0` KV cache) for rapid coding, tool-calling loops, log compression, and scouting code slices. |
| **Tier-2: Deep Strategist** | `agx-orin` | NVIDIA Jetson AGX Orin (32 GB Unified RAM) | **`Qwen2.5-32B-Instruct` (`:8080`):** `llama-server` (`24,576` ctx, `q8_0` KV cache, Flash Attention, `--parallel 1`) for complex architecture, root-cause diagnostics, and code surgery.<br>**Vision (`:8082`):** On-demand `Qwen2.5-VL-7B` systemd socket. |
| **Edge & Gateway** | `pihole` & Workers | Raspberry Pi 4/5 (`pihole`, `appliance`, `pi4-worker-01`, optional `sandbox`) | Pi-hole DNS, Caddy reverse proxy, Tailscale Serve HTTPS gateway (trusted mobile PWA + microphone access), and lightweight edge workers. |

### 3.7 Naming Reconciliation: "Tier-0 Router" vs. "Sensory & Memory Hub"

The README labels Tier-0 as the **Sensory & Memory Hub**. The `lab-runner/config.py` file, however, defines a distinct router endpoint on that same node:

```python
ROUTER_URL = os.getenv("ROUTER_URL", f"http://{ORIN_NANO_HOST}:8085/v1")
```

So there are **two different things** that are easy to conflate:

1. **The router endpoint** — `ROUTER_URL`, defaulting to `http://192.168.1.116:8085/v1` on `orin-nano` (Tier-0).
2. **The tier selector** — the `_get_active_llm` function, which the README places on `ai-master` (the control plane).

The provided context documents the *URL* of the Tier-0 router but not what service backs `:8085`. Treat "Tier-0 Router" as shorthand for the Tier-0 node's `:8085` endpoint, and keep tier *selection* logic mentally separate — it lives on the control plane.

---

## 4. Memory & VRAM Isolation

This is the physical heart of the design. Each workload class gets its own memory domain, and no two classes share one:

| Workload class | Model / pipeline | Memory domain it occupies |
| :--- | :--- | :--- |
| Deep reasoning | `Qwen2.5-32B-Instruct` | `agx-orin` — 32 GB **unified** RAM |
| Fast coding / tool loops | `Qwen2.5-Coder-14B-Instruct` | `z170n` — 11 GB **discrete VRAM** (~484 GB/s) |
| Voice + embeddings | `faster-whisper`, `Kokoro-82M`, `FastEmbed`, `Qdrant` | `orin-nano` — 16 GB **unified** RAM + NVMe |
| Orchestration only | FastAPI harness, tool registry | `ai-master` — 16 GB RAM, **no weights, no vector DB** |

Three isolation mechanisms are visible in the source:

1. **Physical separation.** The 32B model never shares unified RAM with the 14B model, and neither shares bandwidth with the STT/TTS/embedding pipeline. This is goal #1 made literal.
2. **Discrete vs. unified split.** Tier-1 runs on *discrete* VRAM with a stated ~484 GB/s bandwidth figure

---
*Auto-curated by Raphael (`agx-orin`) from Git on 2026-12-06 07:41 UTC.*
