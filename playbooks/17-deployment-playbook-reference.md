# Deployment Playbook Reference

This page documents every Ansible playbook in the `homelab-iac` repository, what it installs, how each service works, and how the pieces are wired together on the Jetson AGX Orin node.

---

## Node Inventory

| Node | Role | Key Services |
|---|---|---|
| `agx-orin` | Tier-2 Deep Strategist | llama-server, Qdrant, RAG API, Kokoro TTS |

**Hardware:** NVIDIA Jetson AGX Orin Developer Kit · aarch64 · 32 GB RAM · NVMe storage · Ubuntu 26.04.1 LTS · Docker enabled.

All services run as user `maynard`. All playbooks use `become: true` for privileged operations.

---

## Playbook Catalog

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-llm.yml` | agx-orin | Build llama.cpp, deploy Qwen2.5-32B |
| `deploy-agx-llamacpp-qwen4.yml` | agx-orin | Deploy Qwen4-35B-A3B with CUDA opts |
| `deploy-orin-rag.yml` | agx-orin | Qdrant container + FastEmbed RAG API |
| `deploy-orin-kokoro.yml` | agx-orin | Kokoro-82M ONNX TTS + DSP |

---

## LLM Inference — llama-server

### What Gets Installed

**`deploy-orin-llm.yml`** clones `llama.cpp` from GitHub, compiles it with CUDA targeting the Orin's SM 87 architecture (`-DCMAKE_CUDA_ARCHITECTURES=87`), and downloads the **Qwen2.5-32B-Instruct Q4_K_M** GGUF model (~19.8 GB) from Hugging Face. It also creates a 16 GB NVMe swapfile at `/swapfile` for unified memory headroom.

**`deploy-agx-llamacpp-qwen4.yml`** deploys **Qwen4-35B-A3B** (UD-IQ4_XS quantization, split across two GGUF shards) with additional optimizations:

- `-ngl 99` — offload all layers to GPU
- `-ctk q8_0` / `-ctv q8_0` — quantized key/value cache tensors
- `-fa on` — flash attention enabled
- `--spec-type draft-mtp` — speculative decoding with multi-token prediction
- `--spec-draft-n-max 2` — up to 2 draft tokens per step
- `--load-mode mmap` / `--lazy-mode on` — memory-mapped lazy loading

### Ports & systemd

| Service | Port | Unit File |
|---|---|---|
| llama-server (32B) | 8080 | `/etc/systemd/system/llama-server.service` |
| llama-server (Qwen4) | 8080 | `/etc/systemd/system/llama-server.service` |

Both playbooks write the same unit file path — running them is mutually exclusive. The service depends on `network-online.target` and `jetson-clocks.service`, restarts on failure after 5 seconds, and runs as `maynard`.

### Data Flow

```
User/Control Plane → HTTP :8080 → llama-server → GGUF model on NVMe
```

The server exposes an OpenAI-compatible API (`/v1/chat/completions`, `/v1/completions`). Context size is 24576 tokens (32B) or 32768 tokens (Qwen4).

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

**`deploy-orin-rag.yml`** sets up two components:

1. **Qdrant** — a vector database running in a Docker container (`raphael-qdrant`) with NVMe-backed storage at `/opt/raphael-rag/qdrant_storage`.
2. **RAG API server** — a FastAPI app using `fastembed` (BAAI/bge-small-en-v1.5, 384-dim embeddings) and `qdrant-client` for semantic indexing and search.

### Ports & Storage

| Component | Port | Storage Path |
|---|---|---|
| Qdrant (Docker) | 6333 | `/opt/raphael-rag/qdrant_storage` |
| RAG API (Uvicorn) | 8002 | `/opt/raphael-rag/cache` (embeddings) |

### Data Flow

```
sync_rag script → POST :8002/index → FastEmbed encodes chunks
                → Qdrant :6333 stores vectors (collection: homelab_knowledge)

llama-server / control plane → POST :8002/search → top-k chunks returned
```

The API supports filtering by `source`, `status`, `project`, and `target_hw`. Deleted document paths are sent during incremental sync (commit `dfe0085`). OtterWiki is included in `sync_rag` (commit `aafa184`).

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

**`deploy-orin-kokoro.yml`** deploys a FastAPI TTS sidecar at `/opt/raphael-multimodal/tts/` using:

- **kokoro-onnx** — ONNX-optimized Kokoro-82M model (~82M parameters)
- **soundfile** — WAV output encoding
- **Fitted Great Sage DSP** — mathematically tuned post-processing (pitch lift 1.08, pre-emphasis, multi-tap reverb, stereo widening)

### Port & Paths

| Component | Port | Model Path |
|---|---|---|
| Kokoro TTS server | 8880 | `/opt/raphael-multimodal/tts/kokoro/` |

Model files: `kokoro-v1.0.onnx`, `voices-v1.0.bin`, `raphael_dsp.json`.

### Data Flow

```
Control plane → POST :8880/tts {text, voice} → Kokoro ONNX inference
            → DSP post-processing → WAV response
```

The DSP parameters are fitted to minimize MSE loss (0.20101) against a target voice profile, giving the output a distinctive "crystalline" character.

---

## How It All Wires Together

```
┌─────────────────── agx-orin ───────────────────┐
│                                                 │
│  llama-server :8080 ←→ Qdrant :6333            │
│       ↑                    ↑                    │
│       │  search results    │  vectors           │
│       │                    │                    │
│  RAG API :8002 ────────────┘                    │
│                                                 │
│  Kokoro TTS :8880 (voice output)               │
└─────────────────────────────────────────────────┘
         ↕ HTTP (LAN)
   Control Plane (ai-master)
```

The control plane (`ai-master`) orchestrates all services: it queries the RAG API for context, sends augmented prompts to llama-server, and optionally routes responses through Kokoro for voice output. Qdrant is synced on every commit via `sync_rag`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU programming platform; llama.cpp compiles with CUDA for GPU acceleration on the Orin |
| **SM 87** | Streaming Multiprocessor 8.7 | The compute capability of the Orin's GPU; must be targeted at compile time for correct kernels

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:05 AM EST.*
