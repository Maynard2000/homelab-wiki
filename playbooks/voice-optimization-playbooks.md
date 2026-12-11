# Voice Optimization Playbooks

## Overview

The homelab's voice pipeline is a multi-hop, latency-optimized chain that converts text into a natural-sounding spoken response. Rather than a single monolithic service, the architecture splits work across three machines — each handling one stage of the pipeline — orchestrated by Ansible playbooks and kept alive by dedicated systemd units.

## Pipeline Architecture at a Glance

| Node | Role | Key Port |
|------|------|----------|
| `orin-nano` (`192.168.1.50`) | Base prosody synthesis (TTS) | 8880 |
| `z170n` (`192.168.1.100`) | Neural voice conversion (RVC) | 8890 |
| `pi4-worker-01` (`192.168.1.60`) | Web API / orchestration | 5000 |

> **Note:** The existing wiki page listed Kokoro on port 8080/8443 and a separate Web API on port 5000. Canonical sources confirm Kokoro now runs on **port 8880** on `orin-nano`, and a second hop — **RVC voice conversion on port 8890** on `z170n` — has been added. The stale port references (8080, 8443) and the standalone "Web API" description are **pruned** as outdated.

## Service Details

### Hop 1 — Base Prosody Synthesis (Kokoro TTS)

- **Engine:** Kokoro-82M, a lightweight neural text-to-speech model.
- **Voice profile:** `af_aoede` at `speed=0.94`.
- **Output:** 24 kHz mono WAV, ~1.7 s synthesis latency.
- **Host:** `orin-nano` (`192.168.1.50`), port **8880**.
- **Systemd unit:** `raphael-tts.service`.
- **Playbook:** `homelab-iac/playbooks/deploy-orin-multimodal.yml` — deploys the TTS engine and verifies voice model files are present on disk.

### Hop 2 — Neural Voice Conversion (RVC)

- **Model:** Custom RVC v2 checkpoint `great_sage_en.pth` + `great_sage_en.index` (IVF298, 40 kHz, 400 epochs trained on 68 verified Mallorie Rodak English dub clips).
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled) co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GB headroom).
- **Host:** `z170n` (`192.168.1.100`), port **8890**.
- **Systemd unit:** `raphael-rvc.service`.

### Orchestration Layer

The orchestration layer on `pi4-worker-01` (`192.168.1.60`) manages the full pipeline flow:

1. **Opener playback:** Pre-recorded openers served from `/static/openers/` at 0 ms latency, followed by a 380 ms cadence pause.
2. **Body synthesis:** The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop chaining:** Text is sent to Kokoro on `orin-nano:8880` for base prosody synthesis, then the resulting audio is forwarded to RVC on `z170n:8890` for neural voice conversion.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-multimodal.yml` | `orin-nano` | Deploy Kokoro TTS, verify voice model files |
| (RVC deploy) | `z170n` | Deploy RVC v2 model + inference server |

The `deploy-orin-multimodal.yml` playbook includes a health-check task that confirms the TTS engine responds with `{"status": "ok", "voice_loaded": true}` by checking that the voice model file exists on disk via `os.path.exists(VOICE_PATH)`.

### Systemd Units

- **`raphael-tts.service`** on `orin-nano` — keeps the Kokoro-82M inference server alive on port 8880.
- **`raphael-rvc.service`** on `z170n` — keeps the RVC v2 conversion server alive on port 8890.

Both units are configured to restart on failure, ensuring the voice pipeline remains available without manual intervention.

### Data Flow

```
Text Input
  → pi4-worker-01:5000 (orchestrator)
    → orin-nano:8880 (Kokoro TTS → 24 kHz WAV)
      → z170n:8890 (RVC voice conversion → 40 kHz output)
        → Final audio response
```

The parallel opener/body fetch strategy ensures perceived latency stays low: the opener plays instantly from cached static files while the two-hop synthesis chain processes the body text concurrently.

### VRAM Co-Residency on `z170n`

The RVC service shares GPU memory with `llama-server.service` (the local LLM inference server running with `--ctx-size 8192`). Total VRAM usage sits at approximately 10,485 MiB out of 11,264 MiB available, leaving ~0.4 GB headroom. CUDA graph capture is disabled for RVC to avoid additional memory allocation that could trigger an OOM condition.

## Recent Changes

Recent commits have focused on hardening and integration:

- **Tool safety invariant sync** (`f29edaa`): The prompt's tool safety rules are now synchronized with `harness_policy.MUTATING_TOOLS`, ensuring the voice pipeline's orchestration layer respects mutation boundaries.
- **Watchdog hardening** (`dac8ccd`): Two-stage stall abort logic, ticket deduplication, max-sequence IDs, and secret redaction have been added — critical for preventing voice pipeline hangs from cascading into the broader automation stack.
- **Harness refactor** (`3b90bcc`): The orchestration harness now uses a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE), making the voice pipeline's integration with the agent harness more predictable and debuggable.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | The core capability — converting text into audible speech via Kokoro-82M |
| RVC | Retrieval-based Voice Conversion | Second-hop neural conversion that transforms generic TTS output into a custom voice identity |
| STT | Speech-to-Text | The inverse pipeline (Whisper-based) that captures voice input |
| IVF298 | Inverted File Index with 298 clusters | The indexing structure in the RVC model that speeds up voice similarity retrieval during conversion |
| WAV | Waveform Audio File Format | The uncompressed audio container used between pipeline hops (24 kHz mono from Kokoro) |
| VRAM | Video RAM | GPU memory — critical constraint since RVC and llama-server share the same GPU on `z170n` |
| OOM | Out of Memory | The failure mode avoided by disabling CUDA graph capture and monitoring VRAM headroom |
| CUDA | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for both RVC inference and LLM serving |
| IaC | Infrastructure as Code | The Ansible playbook approach that makes voice service deployment reproducible and version-controlled |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:13 AM EST.*
