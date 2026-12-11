# Voice Optimization Node

## Overview

The Voice Optimization Node is a text-to-speech (TTS) service deployed on the homelab's Jetson Orin Nano. It runs the **Kokoro-82M** model — a compact neural speech engine with 82 million parameters — behind a lightweight FastAPI server that exposes an OpenAI-compatible audio synthesis endpoint. The node acts as **Hop 1** in a multi-stage voice pipeline: upstream services (such as the lab-runner agent) send text requests and receive 24 kHz mono WAV audio, which is then forwarded to a downstream neural voice conversion stage on the Z170 node for final timbre shaping.

---

## What Is Installed & Configured

| Component | Role |
|-----------|------|
| **Kokoro-82M** | Neural TTS model (82M parameters) |
| **FastAPI server** | HTTP wrapper exposing `/v1/audio/speech` and `/health` |
| **DSP pipeline** | Stereo normalization & clipping guard |
| **Ansible playbook** | `deploy-orin-kokoro.yml` for provisioning |

The service is deployed via the Ansible playbook `homelab-iac/playbooks/deploy-orin-kokoro.yml`, which targets the Orin node and installs all dependencies, model weights, and the Python server. The systemd unit is named **`raphael-tts.service`**.

---

## Node & Network Summary

| Node (`IP`) | Service | Port |
|-------------|---------|------|
| `orin-nano` | `raphael-tts.service` | `8880` |
| `z170n` | `raphael-rvc.service` | `8890` |

> **Note:** Exact IPv4 addresses are maintained in the homelab inventory files. The Orin Nano hosts TTS synthesis; the Z170 node hosts downstream voice conversion.

---

## What Each Component Does (Plain English)

### Kokoro-82M Engine

A small but capable neural TTS model. It converts input text into natural-sounding speech audio. The default voice profile is `af_aoede` with a speaking speed of `0.94`. Synthesis latency is approximately **1.7 seconds** per request, producing **24 kHz mono WAV** output.

### FastAPI Server

A thin HTTP layer that wraps the Kokoro model. It exposes two endpoints:

- **`/v1/audio/speech`** — accepts a JSON body with `input` text, `voice`, and `speed` parameters; returns a WAV audio stream. This is OpenAI-compatible, meaning any client built for the OpenAI TTS API can point here with a base-URL swap.
- **`/health`** — a lightweight liveness probe for monitoring and systemd health checks.

### DSP Pipeline (Clipping Guard)

The playbook embeds a digital signal processing safety step. After synthesis, the server checks the peak amplitude across both stereo channels. If the peak exceeds **0.96** (normalized), the audio is scaled down to prevent clipping and distortion. This is a simple but critical guard — without it, occasional loud phonemes could produce audible artifacts in the final output.

### Hop 2 — Neural Voice Conversion (Z170 Node)

The 24 kHz mono WAV from Hop 1 is forwarded to the Z170 node, which runs **`raphael-rvc.service`** on port **8890**. This stage uses a custom **RVC v2** model (`great_sage_en.pth` + `great_sage_en.index`) trained for 400 epochs on 68 verified English dub clips. Key runtime details:

- **Model config:** IVF298 indexing, 40 kHz output sample rate
- **GPU runtime:** CUDA (`cuda:0`, `is_half=True`), CUDA graph capture disabled
- **VRAM co-residency:** Runs alongside `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy-orin-kokoro.yml`) targets the Orin Nano node.
2. It installs Python dependencies, downloads Kokoro-82M model weights, and writes the FastAPI server script.
3. A **systemd unit** (`raphael-tts.service`) is created to run the server as a persistent process, ensuring it starts on boot and restarts on failure.
4. The service binds to port **8880** on the Orin Nano.

### Data Flow Through the Voice Pipeline

The full pipeline follows a two-hop architecture:

1. **Opener playback** — Pre-recorded opener audio files are served from `/static/openers/` with `0ms` latency, followed by a `380ms` cadence pause. Whisper `word_end` trimming is used for precise timing.
2. **Hop 1 (Orin Nano, `:8880`)** — The spoken body text is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays. Kokoro-82M synthesizes the text into 24 kHz mono WAV.
3. **Hop 2 (Z170, `:8890`)** — The WAV is sent to the RVC service for neural voice conversion, applying the custom timbre model and pitch parameters (`F0_UP_KEY`). The final output is shaped to the target voice profile.

### RAG & Knowledge Sync

Recent commits show the voice pipeline's documentation and knowledge base are kept in sync:

- **OtterWiki** is included in `sync_rag`, ensuring wiki content is indexed.
- **Qdrant** (vector database) is synced on every commit, keeping semantic search current.
- Deleted document paths are sent during incremental `sync_rag` to prevent stale entries.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core function of this node — converting text into spoken audio |
| **STT** | Speech-to-Text | The inverse operation; used elsewhere in the pipeline for voice input |
| **DSP** | Digital Signal Processing | The clipping guard and normalization logic that protects audio quality |
| **RVC** | Retrieval-based Voice Conversion | The Hop 2 model that reshapes raw TTS output into a target voice timbre |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used between pipeline hops |
| **VRAM** | Video RAM | GPU memory; the Z170 node runs RVC and LLM inference in ~10.5 GiB of shared VRAM |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for neural inference on both nodes |
| **IVF** | Inverted File Index | The indexing structure (IVF298) used by the RVC model for efficient audio retrieval |
| **API** | Application Programming Interface | The HTTP interface through which clients request speech synthesis |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — all server config is version-controlled and reproducible |
| **RAG** | Retrieval-Augmented Generation | The knowledge sync system that keeps documentation and vector stores current |
| **KV-cache** | Key-Value Cache | GPU memory used by `llama-server` for attention caching; competes with RVC for VRAM |
| **MoE** | Mixture of Experts | A model architecture pattern; not used here but relevant to understanding why Kokoro-82M is compact |
| **OOM** | Out of Memory | A critical failure mode; the Z170 node has only ~0.4 GiB VRAM headroom, making OOM a real risk |
| **TTL** | Time to Live | Relevant to cache and DNS entries; less critical here but important in broader homelab networking |
| **AST** | Abstract Syntax Tree | Used

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:00 AM EST.*
