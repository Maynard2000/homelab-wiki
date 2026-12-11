# Voice Optimization Node

## Overview

The Voice Optimization Node is a text-to-speech (TTS) service deployed on the homelab's Jetson Orin Nano hardware. It runs the **Kokoro-82M** model — a compact neural speech engine — behind a lightweight FastAPI server that exposes an OpenAI-compatible audio synthesis endpoint. The node acts as **Hop 1** in a multi-stage voice pipeline: upstream services (such as the lab-runner agent) send text requests and receive 24 kHz mono WAV audio, which is then forwarded to a downstream neural voice conversion stage on the Z170 node for final timbre shaping.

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
| `orin-nano` *(IP from inventory)* | `raphael-tts.service` | `8880` |
| `z170n` *(IP from inventory)* | `raphael-rvc.service` | `8890` |

> **Note:** Exact IPv4 addresses are maintained in the homelab inventory files. The Orin Nano hosts TTS synthesis; the Z170 node hosts downstream voice conversion.

---

## What Each Component Does (Plain English)

### Kokoro-82M Engine

A small but capable neural TTS model. It converts input text into natural-sounding speech audio. The default voice profile is `af_aoede` with a speed factor of `0.94`. Output is **24 kHz mono WAV** with approximately **1.7 seconds** of synthesis latency per request.

### FastAPI Server

A thin HTTP layer that wraps the Kokoro model. It exposes two endpoints:

- **`/v1/audio/speech`** — accepts a JSON body with text and voice parameters, returns a WAV audio stream. This is OpenAI-compatible, meaning any client built for the OpenAI TTS API can point here with a simple base-URL swap.
- **`/health`** — a lightweight liveness probe for monitoring and systemd health checks.

### DSP Pipeline

A post-processing stage baked into the server. It performs:

- **Stereo normalization** — ensures left and right channels are balanced.
- **Clipping guard** — if the peak amplitude exceeds `0.96`, the signal is attenuated to prevent audible distortion or digital clipping in downstream stages.

### Downstream: Neural Voice Conversion (Hop 2)

The Z170 node runs `raphael-rvc.service` on port `8890`, which applies a custom **RVC v2** model (`great_sage_en.pth` + `great_sage_en.index`) to reshape the raw TTS output into a target voice timbre. Key details:

- **Model:** IVF298 index, 40 kHz, trained for 400 epochs on 68 verified English dub clips.
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`), co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM.
- **Parameters:** Pitch key (`F0_UP_KEY`) is redacted in canonical files.

---

## How It Is Deployed & Wired Together

### Ansible Provisioning

The playbook `homelab-iac/playbooks/deploy-orin-kokoro.yml` handles:

- Installing Python dependencies and model weights on the Orin Nano.
- Writing the FastAPI server script (including the DSP normalization/clipping logic).
- Configuring the `raphael-tts.service` systemd unit to start on boot and restart on failure.

### Data Flow Through the Voice Pipeline

1. **Opener playback** — Pre-recorded audio files served from `/static/openers/` play instantly (`0ms`), followed by a `380ms` cadence pause. Whisper `word_end` trimming aligns timing.
2. **Hop 1 — Base Prosody Synthesis** (`orin-nano:8880`) — The spoken body text (capped to the first 2 declarative sentences, up to 260 characters) is sent to the Kokoro TTS endpoint. This fetch happens in parallel while the opener plays. Output: 24 kHz mono WAV.
3. **Hop 2 — Neural Voice Conversion** (`z170n:8890`) — The raw WAV is forwarded to the RVC service, which applies the custom voice model to produce the final output in the target timbre at 40 kHz.

### Port Map

- **`8880`** — Kokoro TTS (Orin Nano)
- **`8890`** — RVC voice conversion (Z170)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core function of this node — converting written text into spoken audio. |
| **STT** | Speech-to-Text | The inverse pipeline stage (handled by a separate service); understanding both sides clarifies the full voice loop. |
| **DSP** | Digital Signal Processing | The normalization and clipping guard logic that cleans audio before it leaves the node. |
| **RVC** | Retrieval-based Voice Conversion | The Hop 2 model that reshapes raw TTS output into a specific target voice. |
| **IVF** | Inverted File (index) | The search index structure used by the RVC model to find similar audio features during conversion. |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used for all intermediate pipeline outputs. |
| **VRAM** | Video RAM | Memory on the GPU; the Z170 node must fit both the RVC model and `llama-server` within its ~11 GiB budget. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both the RVC service and LLM inference rely on it. |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — all node configuration is version-controlled and reproducible. |
| **API** | Application Programming Interface | The HTTP interface (`/v1/audio/speech`) that lets other services call TTS without knowing internal model details. |
| **KV-cache** | Key-Value Cache | GPU memory used by transformer models to store attention keys/values; relevant to the VRAM co-residency constraint on Z170. |
| **MoE** | Mixture of Experts | A model architecture pattern; not used here but relevant when comparing model sizes across the homelab. |
| **OOM** | Out of Memory | A critical failure mode when VRAM is exhausted — the tight co-residency budget on Z170 makes OOM a real risk. |
| **AST** | Abstract Syntax Tree | Used by the repo mapper tool elsewhere in the homelab; not directly part of voice but appears in related wiki planning. |
| **TTL** | Time to Live | A cache/record expiry concept; relevant if audio files or API responses are cached with expiration. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:16 AM EST.*
