# Voice Optimization Playbooks

## Overview

The Voice Optimization Playbooks are Ansible-driven automation tools that deploy and manage a local text-to-speech (TTS) pipeline in the homelab. The core workload runs a **Kokoro-82M** speech-synthesis engine behind a lightweight FastAPI service, deployed primarily to the Jetson AGX Orin node. Supporting playbooks handle training workflows and audio post-processing via `ffmpeg`.

---

## Installed & Configured Components

| Component | Role |
|-----------|------|
| **Ansible** | Automation engine; orchestrates all deploys |
| **Kokoro-82M** | TTS model (82M params) for speech synthesis |
| **FastAPI** | Python web framework exposing the TTS API |
| **NumPy** | DSP processing (peak normalization, stereo mixing) |
| **ffmpeg** | Audio encoding/conversion in training pipelines |

> **Pruned from prior wiki:** Nginx, Prometheus, Grafana, Kubernetes, RabbitMQ, Redis, PostgreSQL, Fluentd, Elasticsearch, and Kibana do **not** appear in any canonical playbook or RAG snippet for this subsystem. They have been removed as stale references.

---

## What Each Component Does (Plain English)

- **Kokoro-82M** — A compact neural TTS model that converts text input into stereo WAV audio. It runs locally on the Orin's GPU, avoiding cloud dependencies.
- **FastAPI service** — Wraps the model in two endpoints:
  - `GET /health` — returns engine status, active voice, and DSP config.
  - `POST /v1/audio/speech` — accepts a JSON body with `input` (text), `voice` (default `af_aoede`), and `response_format` (default `wav`), then returns synthesized audio bytes.
- **DSP layer** — After the model generates left/right channels, a peak-normalization step ensures no channel exceeds 96% amplitude (preventing clipping). Audio is clipped to `[-1.0, 1.0]`, converted to 16-bit PCM stereo, and returned as raw bytes.
- **ffmpeg (training playbook)** — Used in `deploy_raphael_train_z170n.yml` for audio preprocessing during model fine-tuning workflows on the Z170N node.

---

## Deployment & Wiring

### Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-kokoro.yml` | AGX Orin | Deploy Kokoro TTS service |
| `deploy_raphael_train_z170n.yml` | Z170N | Training/preprocessing pipeline |

### Data Flow

1. **Client** sends `POST /v1/audio/speech` with text + voice selection.
2. **FastAPI** loads the Kokoro engine (lazy-init via `get_engine()`).
3. **Model inference** produces raw left/right float arrays.
4. **DSP normalization** scales channels if peak > 0.96, clips, stacks to stereo, converts to `int16` PCM.
5. **Response** returns the WAV byte stream to the caller.

### Key Configuration Details

- **Default voice:** `af_aoede`
- **Output format:** WAV (16-bit PCM, stereo)
- **Peak threshold:** 0.96 (soft limiter)
- **Sample encoding:** `np.int16` (range ±32767)

### Inventory & Node Naming

Per recent commits, the worker node formerly named `pi4-worker-01` has been **renamed to `worker-01`** across telemetry metadata, triage scripts, and the Ansible inventory (`inventory.ini`). The Orin node is referenced as `agx-orin` in harness/telemetry contexts.

---

## Recent Changes (from Git Log)

- **`reset_sandbox` tool** added to the mutating-tools confirmation gate — ensures sandbox resets (overlayroot immutable resets) require explicit confirmation before execution.
- **Boot timestamp verification** — `reset_sandbox` now passes `homelab-iac inventory.ini` and verifies the boot timestamp actually changed post-reset.
- **Hang-watchdog** — A 180-second background watchdog is wired into task heartbeats and the ticket engine, catching stalled synthesis jobs.
- **Tool hardening** — `create_tool` now strips fence/think tokens and retries on syntax errors.

---

## Summary

The voice subsystem is a lean, self-contained TTS deployment: Ansible pushes the Kokoro model and FastAPI wrapper to the Orin, which serves speech synthesis on demand with built-in DSP safety. No external message brokers, databases, or container orchestrators are involved — it's a direct model-to-API pipeline optimized for low-latency local inference.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:57 AM EST.*
