# TTS Training & Voice Model Playbooks

## Overview

The homelab maintains a custom text-to-speech voice — the **"Great Sage"** — across two machines. **orin-nano** runs the primary GPT-SoVITS v2 engine for high-quality voice cloning and hosts a FastAPI sidecar adapter. **worker-01** runs a lightweight Piper ONNX-based fallback server. An autonomous nightly training loop fine-tunes the voice model, evaluates it against benchmark prompts, and promotes the best checkpoint automatically.

---

## 1. What Is Installed & Configured

| Component | Host (`IP`) | Path / Service | Purpose |
|---|---|---|---|
| GPT-SoVITS v2 engine | `orin-nano` | `/opt/gpt-sovits/repo` | Core TTS model (voice cloning + synthesis) |
| Python venv | `orin-nano` | `/opt/gpt-sovits/venv` | Isolated Python 3.10 env with CUDA |
| Training dataset | `orin-nano` | `/opt/raphael-tts-dataset/train_sage` | 8 verified Great Sage clips (WAV) |
| Isolated source audio | `orin-nano` | `/opt/raphael-tts-dataset/isolated` | UVR-separated vocal stems |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights` | Trained `.pth` / `.ckpt` checkpoints |
| Nightly eval directory | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval` | Candidate WAVs, `state.json`, `history.jsonl` |
| TTS adapter (sidecar) | `orin-nano` | `/opt/raphael-multimodal/tts` | FastAPI proxy with DSP & weight hot-swap |
| Autonomous voice optimizer | `orin-nano` | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` | Fine-tune + eval + promote loop |
| Fine-tune runner | `orin-nano` | `run_sage_finetune.py` | 5-step GPT-SoVITS fine-tune pipeline |
| Piper TTS server | `worker-01` | `/opt/piper/server.py` | Lightweight ONNX fallback synthesis |

> **Note:** The deprecated `nightly_tts_trainer.py` has been removed from `orin-nano` by the `nightly-tts-train.yml` playbook. Its logic now lives in `autonomous_voice_optimizer.py`.

---

## 2. What Each Service Does (Plain English)

### GPT-SoVITS v2 (orin-nano)

The primary speech engine. It takes text, a short reference audio clip of the "Great Sage" voice, and synthesizes new speech that matches the timbre, cadence, and character of that reference. It runs on port **9880** and exposes endpoints like `/tts`, `/set_gpt_weights`, and `/set_sovits_weights` for runtime weight swapping.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of GPT-SoVITS. It:

- **Normalizes cadence** — rewrites "Notice." → "Notice," to enforce the Great Sage's comma-separated speech pattern.
- **Hot-swaps weights** — reads `best_voice_profile.json` and calls the backend's weight endpoints when a newer checkpoint is promoted.
- **Applies DSP** — loads `raphael_dsp.json` for pitch/speed post-processing.
- **Streams audio** — returns chunked WAV responses via `/v1/audio/speech` for low-latency playback.

### Piper TTS Server (worker-01)

A lightweight fallback using the `en_US-amy-medium` ONNX model. It runs on CPU via `onnxruntime`, uses `espeak-ng` for phonemization, and applies custom Raphael DSP (slight +4% pitch lift, 11 ms harmonic shimmer at 18% wet mix). Serves raw PCM WAV over a simple `ThreadingHTTPServer`. This ensures speech output is always available even if orin-nano is down.

### Autonomous Voice Optimizer (orin-nano)

The nightly training loop that:

1. Fine-tunes GPT-SoVITS on the 8 verified clips using `run_sage_finetune.py`.
2. Synthesizes 3 benchmark prompts with the new checkpoint.
3. Evaluates quality via **MFCC** (Mel-Frequency Cepstral Coefficients) similarity against reference clips.
4. Promotes the best checkpoint to `custom_weights/` and updates `best_voice_profile.json`.
5. Logs results to `history.jsonl` and tracks state in `state.json`.

### Fine-Tune Runner (`run_sage_finetune.py`)

A 5-step pipeline that orchestrates GPT-SoVITS training:

1. **Extract phonemes & BERT features** — uses Chinese-RoBERTa and HuBERT pretrained models.
2. **Train S2 (semantic-to-acoustic)** — the main acoustic model.
3. **Train S1 (text-to-semantic)** — the text conditioning model.
4. **Export weights** — copies final `.pth`/`.ckpt` to `custom_weights/`.
5. **Cleanup** — removes intermediate files.

All steps run on CUDA device 0 with `PYTHONPATH` set to the GPT-SoVITS repo.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|---|---|---|
| `nightly-tts-train.yml` | `orin-nano` | Deploys optimizer, removes deprecated trainer, sets sudoers |
| `deploy_tts.yml` | `worker-01` | Writes Piper server script, restarts service |

The `nightly-tts-train.yml` playbook also configures a sudoers drop-in (`/etc/sudoers.d/raphael-tts-train`) allowing the `maynard` user passwordless `systemctl` control for TTS services only.

### Data Flow

```
[Training Clips (UVR stems)]
        │
        ▼ ffmpeg trim/highpass
[train_sage/wavs/*.wav]
        │
        ▼ run_sage_finetune.py (5 steps)
[custom_weights/*.pth]
        │
        ▼ autonomous_voice_optimizer.py (eval + promote)
[best_voice_profile.json]
        │
        ▼ tts_adapter_server.py (hot-swap on next request)
[GPT-SoVITS backend :9880]
        │
        ▼ /v1/audio/speech (streamed WAV)
[Consumer: Raphael harness / voice output]
```

### Port Map

- **9880** — GPT-SoVITS v2 API (orin-nano, localhost only)
- **8880** — TTS adapter sidecar (orin-nano, exposed to lab network)
- **worker-01 Piper** — `ThreadingHTTPServer` on a configurable port (default varies by systemd unit)

### Key File Paths

- **Voice profile**: `/opt/gpt-sovits/custom_weights/best_voice_profile.json`
- **DSP config**: `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`
- **State tracking**: `/opt/raphael-tts-dataset/nightly_eval/state.json`
- **History log**: `/opt/raphael-tts-dataset/nightly_eval/history.jsonl`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting written text into the Great Sage's voice |
| **STT** | Speech-to-Text | The inverse pipeline; paired with TTS for full voice interaction |
| **DSP** | Digital Signal Processing | Post-processing (pitch shift, shimmer, speed

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:14 AM EST.*
