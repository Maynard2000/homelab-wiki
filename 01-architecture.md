# Homelab Goals & Architectural Philosophy

This page explains *why* the homelab is shaped the way it is — the design goals, the asymmetric three-tier inference stack, the memory/VRAM isolation model, the Git-first IaC discipline, and the storage/network invariants that keep the whole thing reproducible.

Every claim below is traceable to one of three sources:

- `profile_user.yaml` — operator directives, approved behavioral inferences, and active projects
- the `homelab-iac` README — architecture intent, node topology, and end-to-end workflows
- `lab-runner/config.py` — the live endpoint inventory and environment-variable defaults

---

## 1. What Raphael Is

Per the `homelab-iac` README, **Raphael** is a self-hosted, **asymmetric, 3-tier AI homelab assistant and Infrastructure-as-Code (IaC) orchestrator** modeled after the *Great Sage*.

The central design decision is stated plainly:

> Rather than running a single monolithic LLM on one machine, Raphael separates **control-plane orchestration**, **sensory/memory I/O**, **fast tactical execution**, and **deep architectural reasoning** across dedicated local hardware nodes.

That single sentence is the whole philosophy. Instead of one big box trying to do everything, four distinct jobs are given to four distinct machines, each sized for its job.

---

## 2. What This Architecture Promotes

The README's "What This Architecture Promotes" section defines the five goals the topology exists to satisfy:

| # | Goal | What it means in practice |
| :--- | :--- | :--- |
| 1 | **Zero Memory & Bandwidth Contention** | Heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same unified RAM or GPU memory bandwidth. |
| 2 | **Clean Control Plane (`ai-master`)** | The orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management — never heavy model weights or vector databases. |
| 3 | **Reproducible Infrastructure as Code (IaC)** | All worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution. |
| 4 | **Right-Sized Inference Speed vs. Depth** | Everyday queries and tool loops execute at high token rates on dedicated discrete VRAM (`z170n`), while complex planning and multi-file code surgery escalate to a 32B reasoning model (`agx-orin`). |
| 5 | **Local-First Privacy & Resilience** | Voice transcription, Great Sage DSP speech synthesis, semantic RAG search, and LLM inference run 100% locally on the LAN and over Tailscale HTTPS. |

Goal #1 is the *physical* constraint; goals #2–#5 are the *architectural* consequences of respecting it.

---

## 3. The Asymmetric 3-Tier Inference Stack

### 3.1 Tier-0 — Sensory & Memory Hub (`orin-nano`)

Hardware: **NVIDIA Jetson Orin (16 GB Unified RAM, MAXN, NVMe)**.

Tier-0 owns everything that touches the outside world or long-term memory, and no inference model is documented on it in the README topology table:

- **STT (`:8001`)** — `faster-whisper` (`small.en`) with a homelab vocabulary prompt.
- **TTS (`:8880`)** — `Kokoro-82M` plus a fitted Great Sage crystalline stereo DSP.
- **RAG (`:8002` / `:6333`)** — `FastEmbed` (`BAAI/bge-small-en-v1.5`) + `Qdrant` vector DB on NVMe.

The NVMe placement matters: the vector database lives on flash-backed storage on the same node as the embedder, so retrieval does not require crossing to a GPU node.

`config.py` also reveals two Tier-0 endpoints that the README topology table does **not** list:

- `MAPPER_URL` → `http://192.168.1.116:8003` (a structural mapper service; see the "Scout & Surgeon" workflow in §7.3)
- `WIKI_HOST` → defaults to `ORIN_NANO_HOST`, i.e. OtterWiki (`wiki.home`) resolves to `192.168.1.116` by default

### 3.2 Tier-1 — Fast Tactician (`z170n`)

Hardware: **Intel i7-6700K, NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s)**, hostname `maynard-Z170N-Gaming-5`.

- **`Qwen2.5-Coder-14B-Instruct` (`:8080`)** served by `llama-server` with `24,576` context and a `q8_0` KV cache.

Its documented jobs are rapid coding, tool-calling loops, log compression, and scouting code slices. The `~484 GB/s` figure is the point: this node exists because memory bandwidth — not parameter count — is what makes a tool-calling loop feel fast.

This tier is the **default** path. `config.py` reflects that: `MODEL` defaults to `qwen2.5-coder-14b`, and `Z170N_LLM_URL` defaults to `http://192.168.1.103:8080/v1`.

### 3.3 Tier-2 — Deep Strategist (`agx-orin`)

Hardware: **NVIDIA Jetson AGX Orin (32 GB Unified RAM)**.

- **`Qwen2.5-32B-Instruct` (`:8080`)** served by `llama-server` with `24,576` context, `q8_0` KV cache, Flash Attention, and `--parallel 1`.
- **Vision (`:8082`)** — on-demand `Qwen2.5-VL-7B` systemd socket.

Its documented jobs are complex architecture, root-cause diagnostics, and code surgery. Note `--parallel 1`: the 32B model is deliberately serialized, because throughput is not the goal — depth is. The vision model is a **systemd socket**, meaning it is started on demand rather than held resident, which keeps its weights out of RAM until something actually needs them.

In `config.py`, `agx-orin` is reached via `ORIN_HOST` (default `192.168.1.128`), which feeds `ORIN_LLM_URL` (`:8080/v1`) and `VISION_URL` (`:8082/v1/chat/completions`).

### 3.4 The Control Plane (`ai-master`) — Not a Tier

`ai-master` is **Intel Core i5-8500T,

---
*Auto-curated by Raphael (`agx-orin`) from Git on 2026-12-06 07:59 UTC.*
