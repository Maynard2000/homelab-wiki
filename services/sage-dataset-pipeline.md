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

## 2. What Each Component Does (Plain English)

### Dataset Curation Scripts

- **`filter_pure_sage.py`** — Scans every `.wav` in `raw/`, transcribes it with **Faster Whisper** (`small.en` model, CPU int8), then applies two regex filters:
  - `SAGE_START_RE`: keeps only clips that *begin* with Great Sage's signature phrases ("Notice…", "Answer…", "Confirmed…", "Analysis…", etc.)
  - `RIMURU_NOISE_RE`: rejects clips containing casual/human filler words ("gonna", "dude", "heck", etc.)
  - Clips passing both filters are vocal-separated using **UVR-MDX-NET-Inst_HQ_3** (via `audio-separator`), then cleaned with **ffmpeg** (highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM). Output lands in `pure_sage/` with a `pure_sage_manifest.json`.

- **`mine_and_align_sage.py`** — A stricter miner that targets specific **anchor clip IDs** (0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161). It aligns known reference transcripts to audio, producing `verified_sage_dataset.json` and `sage_train.list` in `train_sage/`. Deployed and executed via the **`mine-sage-dataset.yml`** Ansible playbook.

- **`curate_refs.py`** — Fetchable via `inspect-tts-env.yml` for auditing reference clip metadata.

### Finetuning Script

- **`run_sage_finetune.py`** — Orchestrates the full GPT-SoVITS v2 finetuning in 5 steps:
  1. **Extract phonemes & BERT features** — runs the S2 feature extraction pipeline using the pretrained BERT and HuBERT encoders.
  2. **Finetune S2 (generator + discriminator)** — trains the acoustic model on the curated clips.
  3. **Finetune S1 (BERT token predictor)** — adapts the text-to-semantic-token model.
  4. **Export weights** — saves final checkpoints to `/opt/gpt-sovits/custom_weights/`.
  5. **Generate test samples** — produces inference audio for quality verification.

  It builds a `train.list` file mapping each clip to its transcript text, sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS/`, and runs all steps with `CUDA_VISIBLE_DEVICES=0` on the Orin Nano's GPU.

---

## 3. How It's Deployed & Wired Together

### Ansible Orchestration

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py`, runs it, prints summary |
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` for audit |

### Data Flow (Pipeline Stages)

1. **Raw audio** → `raw/*.wav` (source recordings)
2. **Filter & transcribe** → `filter_pure_sage.py` selects Great Sage clips via regex + Whisper STT
3. **Vocal separation** → UVR-MDX-NET isolates vocals → `isolated/`
4. **Audio cleaning** → ffmpeg highpass + denoise + loudnorm → `pure_sage/sage_*.wav`
5. **Strict alignment** → `mine_and_align_sage.py` matches anchor transcripts → `train_sage/verified_sage_dataset.json`
6. **Finetune** → `run_sage_finetune.py` trains S1 + S2 on curated clips → `custom_weights/`

### Key Technical Details

- **Audio format**: All processed clips are 32 kHz, mono, 16-bit PCM (`.wav`)
- **STT engine**: Faster Whisper `small.en` on CPU with int8 quantization and VAD filtering
- **Vocal separation model**: `UVR-MDX-NET-Inst_HQ_3.onnx`
- **ffmpeg audio chain**: `highpass=f=85,afftdn=nf=-25,loudnorm=I=-16:TP=-1.5:LRA=7`
- **Finetune experiment name**: `raphael_sage`, logs in `train_sage/logs/raphael_sage/`
- **GPU**: Single device (`CUDA_VISIBLE_DEVICES=0`) on the Orin Nano

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal — generating Great Sage's voice from text |
| **STT** | Speech-to-Text | Used by Whisper to transcribe raw clips for filtering |
| **VAD** | Voice Activity Detection | Whisper's built-in silence trimming; prevents empty transcriptions |
| **BERT** | Bidirectional Encoder Representations from Transformers | Text encoder in GPT-SoVITS that maps input text to semantic representations |
| **HuBERT** | Hidden-Unit BERT | Audio encoder that extracts phonetic features from reference speech |
| **PCM** | Pulse Code Modulation | Raw digital audio format (16-bit samples in this pipeline) |
| **LUFS**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:17 PM EST.*
