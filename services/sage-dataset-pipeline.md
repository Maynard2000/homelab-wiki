# SAGE Dataset Filtering & Finetuning Pipeline

## Overview

This pipeline builds a custom voice model for **Great Sage** (Raphael's persona from *So I'm a Spider, So What?*) using **GPT-SoVITS v2**. It takes raw audio recordings, filters them to isolate only Great Sage–style dialogue, cleans the audio, and then finetunes a pretrained GPT-SoVITS v2 model on the curated dataset. The entire workflow runs on the **Orin Nano** and is orchestrated via Ansible playbooks and standalone Python scripts.

---

## 1. What Is Installed & Configured

| Component | Path / Location | Purpose |
|-----------|----------------|---------|
| Raw dataset directory | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files (unfiltered) |
| Pure SAGE output | `/opt/raphael-tts-dataset/pure_sage/` | Cleaned vocal clips + manifest |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Intermediate vocal separation |
| Training directory | `/opt/raphael-tts-dataset/train_sage/` | Final wavs, logs, `train.list` |
| Dataset venv | `/opt/raphael-tts-dataset/venv/bin/python` | Python env for dataset scripts |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/GPT_SoVITS/` | Model code & pretrained weights |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python env for finetuning |
| Custom weights output | `/opt/gpt-sovits/custom_weights/` | Exported finetuned checkpoints |

**Pretrained model assets** (all under `pretrained_models/` inside the GPT-SoVITS repo):

- `gsv-v2final-pretrained/s2G2333k.pth` — S2 generator checkpoint
- `gsv-v2final-pretrained/s2D2333k.pth` — S2 discriminator checkpoint
- `gsv-v2final-pretrained/s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` — S1 BERT checkpoint
- `chinese-roberta-wwm-ext-large/` — BERT text encoder
- `chinese-hubert-base/` — HuBERT audio encoder

---

## 2. Pipeline Stages — What Each Script Does

### Stage A: `filter_pure_sage.py` — Curate & Clean

This script scans every `.wav` in `/opt/raphael-tts-dataset/raw/` and applies a three-gate filter:

1. **Duration gate** — clips shorter than 2.2 s or longer than 12.0 s are discarded.
2. **SAGE voice gate** — the transcript (produced by **Faster-Whisper** `small.en` on CPU with int8 quantization) must begin with a phrase matching `SAGE_START_RE` (e.g., *"Notice"*, *"Confirmed"*, *"Analysis"*, *"Warning"*).
3. **Noise gate** — the transcript must **not** contain any words from `RIMURU_NOISE_RE` (e.g., *"gonna"*, *"dude"*, *"heck"*), which would indicate Rimuru's casual voice leaked in.

Clips that pass all three gates are then:

- **Vocal-isolated** using `audio_separator` with the **UVR-MDX-NET-Inst_HQ_3** ONNX model (background music/noise removed).
- **Audio-cleaned** via `ffmpeg`: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness-normalized to −16 LUFS with true-peak ceiling −1.5 dB, resampled to 32 kHz mono PCM 16-bit.

Output: cleaned files in `pure_sage/` plus a `pure_sage_manifest.json` with transcripts and durations.

### Stage B: `mine_and_align_sage.py` — Strict Transcript Alignment

Deployed and executed via the **`mine-sage-dataset.yml`** Ansible playbook. This script performs a stricter pass using a hardcoded set of **anchor clip IDs** (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) — known Great Sage lines. It aligns verified transcripts to audio segments and writes:

- `verified_sage_dataset.json` — manifest of confirmed clips
- `sage_train.list` — training list in GPT-SoVITS format

### Stage C: `run_sage_finetune.py` — Model Finetuning

This is the final training orchestrator. It runs a **5-step pipeline** inside the GPT-SoVITS repo:

1. **Prepare audio** — copies anchor clips from `isolated/`, applies highpass at 80 Hz, resamples to 32 kHz mono, writes `train.list` with pipe-delimited format: `filepath|experiment_name|language|transcript`.
2. **Extract phonemes & BERT features** — runs GPT-SoVITS feature extraction using the Chinese RoBERTa text encoder and HuBERT audio encoder.
3. **Finetune S1 (BERT/phoneme model)** — trains the text-to-phoneme alignment model.
4. **Finetune S2 (generator + discriminator)** — trains the acoustic model using `s2G2333k.pth` and `s2D2333k.pth` as starting weights, with `s2.json` config.
5. **Export weights** — saves final checkpoints to `/opt/gpt-sovits/custom_weights/`.

All steps run on **CUDA device 0** (the Orin Nano's integrated GPU) in full precision (`is_half: False`).

---

## 3. How It's Wired Together

### Ansible Orchestration

The **`mine-sage-dataset.yml`** playbook handles deployment:

- **Target host:** `orin-nano`
- Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/` with mode `0755`
- Executes it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`)
- Prints mining summary from stdout

The **`inspect-tts-env.yml`** playbook fetches `curate_refs.py` and `filter_pure_sage.py` from the Orin Nano back to the control node for inspection — a read-only audit path.

### Data Flow

```
raw/*.wav
  │
  ▼
filter_pure_sage.py ──► isolated/ (vocal stems)
  │                      │
  ▼                      ▼
pure_sage/          mine_and_align_sage.py
(pure_sage_manifest.json)     │
                              ▼
                    train_sage/
                    ├── verified_sage_dataset.json
                    ├── sage_train.list
                    └── wavs/
                              │
                              ▼
                    run_sage_finetune.py
                              │
                              ▼
                    custom_weights/ (finetuned .pth)
```

### Key Dependencies

- **Faster-Whisper** (`small.en`, CPU, int8) — speech-to-text for filtering
- **audio-separator** + **UVR-MDX-NET-Inst_HQ_3.onnx** — vocal isolation
- **ffmpeg** — audio cleaning, resampling, format conversion
- **GPT-SoVITS v2** — pretrained model, training framework, and inference engine
- **NumPy** — audio array processing

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal — building a voice model that speaks in Great Sage's style |
| **STT** | Speech-to-Text | Faster-Whisper transcribes raw audio so the filter

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:24 PM EST.*
