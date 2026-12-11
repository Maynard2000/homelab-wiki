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

> **Note:** The deprecated `nightly_tts_trainer.py` has been removed from `train_sage/` by the `nightly-tts-train.yml` playbook and replaced by `autonomous_voice_optimizer.py`.

---

## 2. What Each Service Does (Plain English)

### GPT-SoVITS v2 (orin-nano)

The primary voice engine. GPT-SoVITS is a two-stage model: a **GPT** stage predicts mel-spectrogram tokens from text, and a **SoVITS** stage converts those tokens into waveform audio. It performs **zero-shot voice cloning** — given a short reference clip of the Great Sage's voice, it can synthesize entirely new sentences in that voice. The engine listens on **port 9880** and exposes endpoints like `/tts`, `/set_gpt_weights`, and `/set_sovits_weights` for runtime weight swapping.

### TTS Adapter Sidecar (orin-nano)

A **FastAPI** application at `/opt/raphael-multimodal/tts/tts_adapter_server.py` that sits in front of the raw GPT-SoVITS engine. It provides:

- **OpenAI-compatible endpoint** (`POST /v1/audio/speech`) so any OpenAI TTS client works unchanged.
- **Cadence normalization** — rewrites "Notice." → "Notice," to match the Great Sage's speech rhythm.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints when the profile changes, enabling zero-downtime model promotion.
- **Streaming** — chunks audio back to the caller in 4 KB pieces for low time-to-first-byte.
- **DSP tuning** — applies speed factor (default 1.06×) and references `raphael_dsp.json` for post-processing.

### Autonomous Voice Optimizer (orin-nano)

`autonomous_voice_optimizer.py` orchestrates the nightly training loop:

1. **Fine-tune** — invokes `run_sage_finetune.py` to train on the 8 verified clips.
2. **Evaluate** — synthesizes 3 benchmark prompts via the GPT-SoVITS engine on port 9880, then scores each candidate WAV against a reference clip using **MFCC** (Mel-Frequency Cepstral Coefficients) cosine similarity.
3. **Promote** — if the candidate scores above the current best, copies the new weights into `custom_weights/`, updates `best_voice_profile.json`, and backs up the previous checkpoint to `backup_prev/`.
4. **Log** — appends results to `history.jsonl` and updates `state.json` for observability.

### Fine-Tune Runner (orin-nano)

`run_sage_finetune.py` is a 5-step pipeline:

1. **Extract phonemes & BERT features** — uses Chinese-RoBERTa and HuBERT pretrained models to tokenize text and extract speaker embeddings from the 8 isolated vocal stems.
2. **Prepare S2 data** — formats mel-spectrogram training pairs.
3. **Train S2G** (generator) — fine-tunes the GPT token predictor.
4. **Train S2D** (discriminator) — fine-tunes the VITS-style decoder.
5. **Export weights** — copies final `.pth` files to `custom_weights/`.

All steps run under the CUDA-enabled venv with `PYTHONPATH` set to the GPT-SoVITS repo root.

### Piper TTS Server (worker-01)

A lightweight fallback using **Piper** (ONNX-based neural TTS). The server at `/opt/piper/server.py`:

- Loads `en_US-amy-medium.onnx` via `onnxruntime` with `CPUExecutionProvider`.
- Converts text → IPA phonemes via `espeak-ng`, then maps to model IDs.
- Applies **Raphael DSP**: +4% pitch lift (youthful tone), 11 ms harmonic shimmer at 18% wet mix.
- Synthesis scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Serves WAV over a simple `ThreadingHTTPServer` with a `/health` endpoint.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Actions |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, sets date, restarts Piper |
| `nightly-tts-train.yml` | `orin-nano` | Removes deprecated trainer, deploys optimizer, configures sudoers |

The `nightly-tts-train.yml` playbook also grants the `maynard` user passwordless `systemctl` control for TTS services only via `/etc/sudoers.d/raphael-tts-train`.

### Data Flow

```
[8 UVR vocal stems] → ffmpeg trim/highpass → train_sage/wavs/
        ↓
run_sage_finetune.py (BERT + HuBERT features → S2G/S2D training)
        ↓
custom_weights/*.pth → best_voice_profile.json
        ↓
TTS Adapter (FastAPI, port 9880 backend) → /v1/audio/speech
        ↓
Streaming WAV chunks → homelab clients
```

### Port Map

- **9880** — GPT-SoVITS engine (orin-nano, raw synthesis + weight management)
- **8880** — GPT-SoVITS WebUI (orin-nano, optional interactive interface)
- **80

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:00 PM EST.*
