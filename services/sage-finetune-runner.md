# SAGE Fine-Tune Runner

## Overview

The SAGE Fine-Tune Runner is a two-stage pipeline that trains a custom voice model of the "Great Sage" character (from *So I'm a Spider, So What?*) using the GPT-SoVITS v2 framework. It runs entirely on the **orin-nano** node (Jetson Orin Nano) and is orchestrated via Ansible playbooks from the `homelab-iac` repository. The pipeline takes raw audio clips, filters and isolates the Great Sage's voice, prepares a training dataset, and fine-tunes both the SoVITS (vocoder) and GPT (semantic) models in FP32 precision.

---

## 1. What Is Installed and Configured

| Component | Path / Location | Purpose |
|-----------|----------------|---------|
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/GPT_SoVITS` | Upstream model code & pretrained weights |
| Python venv | `/opt/gpt-sovits/venv` | Isolated Python 3.10 env with CUDA 12.6 libs |
| Custom weights output | `/opt/gpt-sovits/custom_weights` | Trained `.pth` and `.ckpt` files |
| Raw dataset | `/opt/raphael-tts-dataset/raw` | Source WAV clips (mixed audio) |
| Isolated vocals | `/opt/raphael-tts-dataset/isolated` | UVR-separated vocal stems |
| Pure SAGE clips | `/opt/raphael-tts-dataset/pure_sage` | Filtered, cleaned Great Sage-only audio |
| Training directory | `/opt/raphael-tts-dataset/train_sage` | Prepared wavs, logs, and config YAMLs |
| Fine-tune script | `/opt/raphael-tts-dataset/train_sage/run_sage_finetune.py` | Drives the 5-step training |
| Dataset miner script | `/opt/raphael-tts-dataset/mine_and_align_sage.py` | Autonomous clip discovery & alignment |
| Filter script | `filter_pure_sage.py` | Whisper-based SAGE clip filter + UVR separation |
| Systemd services | `raphael-tts`, `gpt-sovits-backend` | Inference servers (stopped during training) |
| Inference port | `127.0.0.1:9880` | GPT-SoVITS backend API endpoint |

---

## 2. What Each Service/Component Does

### Dataset Mining & Filtering

- **`mine_and_align_sage.py`** — Deployed by the `mine-sage-dataset.yml` playbook. It autonomously discovers candidate audio clips, aligns transcripts, and populates the dataset directories.
- **`filter_pure_sage.py`** — Uses `faster-whisper` (small.en model, CPU/int8) to transcribe raw WAVs. It applies two regex gates:
  - **SAGE_START_RE** — matches canonical Great Sage phrases ("notice", "answer", "confirmed", "analysis", etc.)
  - **RIMURU_NOISE_RE** — rejects clips containing Rimuru's casual speech ("gonna", "dude", "heck", etc.)
  - Only clips 2.2–12 seconds that pass both gates survive. Survivors are then run through **UVR-MDX-NET-Inst_HQ_3** (audio-separator) to isolate vocals, followed by ffmpeg post-processing: highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM S16LE. Output lands in `/opt/raphael-tts-dataset/pure_sage` with a `pure_sage_manifest.json`.

### Fine-Tuning Pipeline

**`run_sage_finetune.py`** drives a 5-step GPT-SoVITS v2 training sequence:

1. **Extract phonemes & BERT features** — Uses Chinese-RoBERTa-wwm-ext-large and Chinese-HuBERT-base pretrained models to extract semantic features from each clip.
2. **SoVITS (S2) fine-tune** — Trains the vocoder/speaker model starting from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights.
3. **GPT (S1) fine-tune** — Trains the semantic token predictor starting from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
4. **Export weights** — Final `.pth` and `.ckpt` files are written to `/opt/gpt-sovits/custom_weights`.
5. **Restart inference** — Services are brought back online with the new weights.

All training runs in **FP32** (`is_half: False`) on CUDA device 0 with `PYTHONPATH` set to the repo root and GSV directory.

### Inference Services

- **`gpt-sovits-backend`** — Systemd unit serving the GPT-SoVITS API on `127.0.0.1:9880`.
- **`raphael-tts`** — Systemd unit for the Raphael TTS frontend that consumes the backend.

Both are stopped during training to free the Orin Nano's unified memory, then restarted automatically by the playbook.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target Host | Role |
|----------|-------------|------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies & runs the dataset miner |
| `finetune-gpt-sovits.yml` | `orin-nano` | Full fine-tune orchestration |

### Deployment Flow

1. **`mine-sage-dataset.yml`** copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`, sets mode `0755`, and executes it with the dataset venv Python. Output is captured and displayed.

2. **`finetune-gpt-sovits.yml`** executes in sequence:
   - **Stop services** — `systemd` module stops `raphael-tts` and `gpt-sovits-backend` to free unified memory.
   - **Ensure training dir** — Creates `/opt/raphael-tts-dataset/train_sage` owned by `maynard`.
   - **Copy script** — Deploys `run_sage_finetune.py` from `homelab-iac/files/` to the training directory.
   - **Run training** — Sets `LD_LIBRARY_PATH` to include CUDA 12.6 paths (`cudss`, `cusparselt`, `cuda-12.6/targets/aarch64-linux`, `CUPTI`, and NVIDIA drivers), then invokes the fine-tune script via the GPT-SoVITS venv. Runs **async** with a 1800-second timeout and 15-second poll interval.
   - **Restart services** — Restarts `gpt-sovits-backend` and `raphael-tts` with the new fine-tuned weights.
   - **Health check** — Waits up to 120 seconds for port `9880` on `127.0.0.1` to open, confirming the backend is serving.

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (Whisper + UVR + ffmpeg)
    → pure_sage/*.wav + manifest.json
      → run_sage_finetune.py (ffmpeg prep → train.list)
        → train_sage/wavs/sage_*.wav
          → GPT-SoVITS S2 + S1 training
            → custom_weights/*.pth, *.ckpt
              → gpt-sovits-backend :9880 (inference)
```

### Key Environment Details

- **CUDA libraries** resolved via `LD_LIBRARY_PATH` pointing to `/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/` and `/usr/local/cuda-12.6/`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:59 AM EST.*
