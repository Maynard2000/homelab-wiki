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

### GPT-SoVITS v2 (orin-nano, port 9880)

The primary speech engine. It takes text, a reference audio clip of the "Great Sage" voice, and generates new speech that sounds like that voice. It uses a two-stage architecture: a GPT model predicts phoneme tokens, then a SoVITS (So-VITS) model converts those tokens into a waveform. The engine listens on **port 9880** and exposes endpoints like `/tts` and `/set_gpt_weights` for hot-swapping model checkpoints.

### TTS Adapter Sidecar (orin-nano, FastAPI)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the raw GPT-SoVITS engine. It provides:

- **OpenAI-compatible endpoint** at `/v1/audio/speech` so any OpenAI client can call it.
- **Cadence normalization** — rewrites "Notice." → "Notice," to match the Great Sage's speaking style.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints when new checkpoints are promoted.
- **DSP post-processing** — applies pitch and harmonic shimmer via `raphael_dsp.json`.
- **Streaming** — chunks audio back to the caller in 4 KB pieces for low-latency playback.

### Autonomous Voice Optimizer (orin-nano)

A Python script (`autonomous_voice_optimizer.py`) that runs nightly. It:

1. Invokes `run_sage_finetune.py` to fine-tune the model on the 8 verified clips.
2. Synthesizes 3 benchmark prompts and compares the output against a reference clip using **MFCC** (Mel-Frequency Cepstral Coefficients) similarity.
3. If the candidate scores higher than the current best, it promotes the new weights and updates `best_voice_profile.json`.
4. Logs results to `history.jsonl` and maintains state in `state.json`.

### Fine-Tune Runner — `run_sage_finetune.py` (orin-nano)

A 5-step pipeline that orchestrates GPT-SoVITS training:

1. **Extract phonemes & BERT features** — uses Chinese-RoBERTa and HuBERT pretrained models.
2. **Pre-train S2 GPT** — fine-tunes the GPT token predictor.
3. **Pre-train S2 D** — fine-tunes the discriminator.
4. **Train S2 G** — trains the main GPT model.
5. **Train S2D** — trains the SoVITS decoder.

Each step runs via `subprocess` inside the GPT-SoVITS virtualenv with `CUDA_VISIBLE_DEVICES=0`.

### Piper TTS Server (worker-01)

A lightweight fallback using **Piper** (ONNX-based neural TTS). It runs `server.py` with `onnxruntime` on CPU, using the `en_US-amy-medium` model. It applies custom DSP:

- **+4% pitch lift** for a youthful, crystalline tone.
- **11 ms harmonic shimmer** (18% wet mix) for the "Voice of the World" effect.
- Tuned synthesis scales: `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|---|---|---|
| `nightly-tts-train.yml` | `orin-nano` | Removes deprecated trainer, deploys optimizer, sets sudoers |
| `deploy_tts.yml` | `worker-01` | Writes Piper `server.py`, restarts service |

The `nightly-tts-train.yml` playbook also configures a sudoers drop-in (`/etc/sudoers.d/raphael-tts-train`) allowing the `maynard` user passwordless `systemctl` control for TTS services only.

### Data Flow

```
[8 UVR vocal stems] → ffmpeg trim/highpass → train_sage/wavs/
        ↓
run_sage_finetune.py (5-step GPT-SoVITS fine-tune)
        ↓
custom_weights/*.pth → nightly eval (MFCC comparison)
        ↓
best_voice_profile.json → TTS adapter hot-swaps weights
        ↓
/v1/audio/speech → streaming WAV to caller
```

### Key Ports

- **9880** — GPT-SoVITS engine (orin-nano, localhost only)
- **FastAPI sidecar** — exposed to the homelab network for OpenAI-compatible TTS requests

### Training Dataset

The 8 verified clips (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161) are Great Sage voice lines extracted from source anime audio, isolated via **UVR-MDX-NET-Inst_HQ_3** (a vocal separator model), then trimmed with ffmpeg (80 Hz highpass, silence removal, 32 kHz mono PCM).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:59 AM EST.*
