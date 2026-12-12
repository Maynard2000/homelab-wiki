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

A small but capable neural TTS model. It converts input text into natural-sounding speech audio. The default voice profile is `af_aoede` with a speaking speed of `0.94`. Output is 24 kHz mono WAV with approximately 1.7 seconds of synthesis latency per request.

### DSP Pipeline

A post-processing stage that normalizes stereo channels and applies a clipping guard. If the peak amplitude exceeds 0.96, the signal is scaled down to prevent distortion. This ensures clean audio handoff to the downstream voice conversion stage.

### FastAPI Server

A lightweight HTTP wrapper that exposes:
- **`/v1/audio/speech`** — the main synthesis endpoint (OpenAI-compatible interface)
- **`/health`** — liveness probe for monitoring

---

## How It Is Wired Together (Voice Pipeline)

The full voice pipeline is a two-hop chain:

1. **Hop 0 — Pre-processing (lab-runner):** The agent prepares spoken content. Openers are served from `/static/openers/` with a `380ms` cadence pause. The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.

2. **Hop 1 — Base Prosody Synthesis (`orin-nano:8880`):** The lab-runner sends text to the Kokoro-82M engine via `raphael-tts.service`. The engine returns 24 kHz mono WAV audio (~1.7s latency).

3. **Hop 2 — Neural Voice Conversion (`z170n:8890`):** The raw TTS audio is forwarded to the Z170 node running `raphael-rvc.service`. This uses a custom RVC v2 model (`great_sage_en.pth` + `great_sage_en.index`, IVF298, 40 kHz, trained for 400 epochs on 68 verified clips). It runs on CUDA GPU (`cuda:0`, `is_half=True`) co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM.

---

## Deployment & Automation

- **Provisioning:** The Ansible playbook `homelab-iac/playbooks/deploy-orin-kokoro.yml` handles full setup — dependencies, model weights, Python server, and systemd unit installation.
- **Systemd:** The service runs as `raphael-tts.service` on the Orin Nano, ensuring it starts on boot and restarts on failure.
- **RAG Sync:** Recent commits show the voice pipeline documentation is included in `sync_rag` and Qdrant synchronization on every commit, keeping the knowledge base current.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **TTS** | Text-to-Speech | The core function of this node — converting written text into spoken audio |
| **RVC** | Retrieval-based Voice Conversion | The downstream model that reshapes Kokoro's output into a custom voice timbre |
| **DSP** | Digital Signal Processing | The normalization/clipping guard that cleans audio before handoff |
| **WAV** | Waveform Audio File Format | The output audio format (24 kHz mono) produced by Kokoro |
| **IVF** | Inverted File (index structure) | The indexing method used in the RVC model for efficient voice matching |
| **VRAM** | Video RAM | GPU memory; the RVC service uses ~10.5 GiB of 11.2 GiB available |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for neural inference |
| **API** | Application Programming Interface | The HTTP interface (`/v1/audio/speech`) other services call to request synthesis |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — infrastructure defined in version-controlled YAML |
| **RAG** | Retrieval-Augmented Generation | The knowledge sync system that keeps documentation searchable for the agent |
| **STT** | Speech-to-Text | The inverse operation (used elsewhere in the pipeline for input processing) |
| **MoE** | Mixture of Experts | Not used here, but a related architecture concept for scaling neural models |
| **F0** | Fundamental Frequency (pitch) | The `F0_UP_KEY` parameter controls pitch shifting in the RVC stage |

**Key Concept — Multi-Hop Pipeline:** Rather than one monolithic model, the voice pipeline splits work across specialized nodes. Kokoro handles prosody and clarity (Hop 1), while RVC handles voice identity (Hop 2). This separation allows independent scaling and model swaps without disrupting the other stage.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:13 AM EST.*
