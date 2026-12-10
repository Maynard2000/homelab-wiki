# Voice Optimization Playbooks

## Overview

The Voice Optimization Playbooks cover the deployment and configuration of text-to-speech (TTS) services across the homelab, primarily targeting the **Jetson AGX Orin** as the inference host for the Kokoro TTS engine. Recent work has focused on hardening the deployment pipeline, adding safety gates to mutating tools, and wiring hang-detection into the task engine.

---

## What Is Installed & Configured

### Kokoro TTS Engine (Jetson AGX Orin)

The primary voice service is **Kokoro-82M**, a lightweight neural TTS model deployed on the Jetson AGX Orin via the Ansible playbook `deploy-orin-kokoro.yml`. It exposes a FastAPI-based HTTP server with the following endpoints:

- **`GET /health`** — Returns engine status, active voice model, and DSP configuration.
- **`POST /v1/audio/speech`** — Accepts a JSON body with `input` (text), `voice` (default: `af_aoede`), and `response_format` (default: `wav`). Returns synthesized stereo audio.

The audio pipeline includes a **DSP normalization stage** that:
- Checks peak amplitude across left/right channels.
- Scales down if peak exceeds 0.96 to prevent clipping.
- Clips samples to the `[-1.0, 1.0]` range.
- Converts to 16-bit PCM stereo (`int16`) for WAV output.

### Deployment Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-kokoro.yml` | Jetson AGX Orin | Full TTS provisioning |
| `deploy_raphael_train_z170n.yml` | z170n node | Training workflows |

The Orin playbook handles model loading, DSP setup, and API server configuration. The z170n training playbook invokes `ffmpeg` via subprocess for audio processing tasks.

---

## Recent Changes & Hardening

Recent commits have focused on **operational safety** rather than new voice features:

| Commit | Summary |
|--------|---------|
| `e79e263` | Added `reset_sandbox` to mutating-tools confirmation gate |
| `3aa41d3` | Passes `homelab-iac` inventory.ini; verifies boot timestamp change in `reset_sandbox` |
| `e6c5a74` | Added verified `reset_sandbox` tool for immutable overlayroot reset |
| `4cea7fc` | Hardened `create_tool` fence/think stripping and syntax retry |
| `da25942` | Renamed `pi4-worker-01` → `worker-01` in telemetry, triage, and inventory |
| `5bd72a6` | Wired 180s background hang-watchdog into task heartbeats and ticket engine |

### Key Safety Mechanisms

- **Mutating-tools confirmation gate**: Destructive operations like `reset_sandbox` now require explicit confirmation before execution, preventing accidental node resets.
- **Hang-watchdog (180s)**: A background watchdog monitors task heartbeats. If a task produces no heartbeat for 180 seconds, it is flagged and escalated via the ticket engine — critical for long-running TTS synthesis jobs that could stall.
- **`reset_sandbox` verification**: After a sandbox reset, the tool verifies the operation succeeded by checking that the node's boot timestamp has changed, using the `homelab-iac` inventory for node targeting.

---

## How It's Wired Together

### Data Flow

1. **Client request** → `POST /v1/audio/speech` on the Orin's FastAPI server.
2. **Kokoro-82M engine** synthesizes raw float32 audio tensors.
3. **DSP normalization** scales, clips, and converts to `int16` stereo PCM.
4. **WAV response** returned to the caller.

### Task Engine Integration

The hang-watchdog (`5bd72a6`) ensures that if the TTS synthesis or any downstream task stalls, the system detects it within 180 seconds and opens a ticket — preventing silent failures from going unnoticed.

### Node Naming

Per commit `da25942`, the worker node formerly known as `pi4-worker-01` is now consistently referenced as **`worker-01`** across telemetry metadata, triage logic, and Ansible inventory files. Any references to the old name are stale.

---

## Summary

The voice stack is a single-purpose TTS deployment on the Jetson AGX Orin, provisioned via Ansible and hardened with operational safeguards. Recent work prioritized **reliability** — confirmation gates, hang detection, and verified resets — over new audio features.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:01 PM EST.*
