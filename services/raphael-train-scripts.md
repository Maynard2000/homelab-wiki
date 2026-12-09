# Raphael Train Scripts & Fine-Tuning

## Overview

Raphael's voice training pipeline fine-tunes TTS models to produce the **Great Sage** voice persona across two hardware targets: an **NVIDIA Orin Nano** (ARM, unified memory) running **GPT-SoVITS v2**, and a **z170n workstation** (GTX 1080 Ti) running **Piper**. Both are orchestrated via Ansible playbooks from `homelab-iac`, with Python scripts handling dataset preparation, training, and nightly quality evaluation.

---

## 1. What Is Installed & Configured

| Component | Host | Path | Purpose |
|---|---|---|---|
| GPT-SoVITS v2 repo | `orin-nano` | `/opt/gpt-sovits/repo` | Upstream model code |
| GPT-SoVITS venv | `orin-nano` | `/opt/gpt-sovits/venv` | Python 3.10 + CUDA 12.6 |
| Fine-tune script | `orin-nano` | `/opt/raphael-tts-dataset/train_sage/run_sage_finetune.py` | 5-step training pipeline |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights/` | `.pth` / `.ckpt` checkpoints |
| Nightly trainer | `orin-nano` | `nightly_tts_trainer.py` | Re-eval & re-train loop |
| Nightly eval state | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval/state.json` | Quality history |
| Piper repo | `z170n` | `/opt/raphael-train/piper` | Piper TTS framework |
| Piper venv | `z170n` | `/opt/raphael-train/.venv` | PyTorch, librosa, demucs, etc. |
| Base checkpoint | `z170n` | `/opt/raphael-train/base_ckpt/amy_medium.ckpt` | Transfer-learning base |
| Training runner | `z170n` | `/opt/raphael-train/run_training.sh` | Pauses llama-server during training |
| TTS synthesis worker | `pi4-worker-01` (`192.168.1.196`) | `/opt/raphael-tts/` | ONNX inference on port 8880 |
| Kokoro TTS | `orin-nano` | `/opt/raphael-tts/` | Kokoro model engine |

---

## 2. What Each Component Does

### GPT-SoVITS Fine-Tuning (Orin Nano)

`run_sage_finetune.py` drives a **5-step pipeline** against 8 verified Great Sage clips (IDs `0008`–`0161`):

1. **Dataset prep** — ffmpeg trims isolated vocal stems to 32 kHz mono PCM, writes `train.list` with transcript metadata.
2. **Phoneme & BERT feature extraction** — runs GPT-SoVITS's `f0`/`hubert`/`bert` extractors using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
3. **SoVITS (s2) fine-tune** — trains the VITS-based vocoder from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights in FP32 (`is_half=False`).
4. **GPT (s1) fine-tune** — trains the semantic token model from `s1bert25hz-5kh-longer` checkpoint.
5. **Weight export** — copies final `.pth` and `.ckpt` into `/opt/gpt-sovits/custom_weights/`.

The **nightly trainer** (`nightly_tts_trainer.py`) runs periodic quality evaluation by synthesizing benchmark prompts against the live GPT-SoVITS backend on `127.0.0.1:9880`, extracting MFCC profiles of reference clips via librosa, and comparing cosine similarity. Results are logged to `state.json` and `history.jsonl`. If quality drops below threshold, it triggers re-training.

### Piper Training (z170n)

Deployed by `deploy_raphael_train_z170n.yml`. The playbook installs system dependencies (ffmpeg, espeak-ng, libsndfile), clones `rhasspy/piper`, creates a venv with the full ML stack (PyTorch, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime), builds the `monotonic_align` Cython extension, and downloads the `en_US-amy-medium` base checkpoint for transfer learning. The `run_training.sh` wrapper pauses `llama-server` during training to free GPU memory.

### TTS Inference (pi4-worker-01)

The **Voice Synthesis Worker** runs on `pi4-worker-01` (`192.168.1.196`) as an OpenRC service (`raphael-tts`) on port **8880**. Deployed via `deploy_tts.yml`, it uses native `py3-onnxruntime` + `espeak-ng` with the `en_US-amy-medium.onnx` model. A Python wrapper (`raphael_speak.py`) handles text normalization, phonemization, and ONNX inference.

---

## 3. How It's Wired Together

### Ansible Playbooks & Deployment Flow

| Playbook | Target | Key Action |
|---|---|---|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop services → train → restart |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper env setup |
| `deploy_tts.yml` | `pi4-worker-01` | ONNX TTS worker |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro engine deploy |

### Service Lifecycle (Orin Nano)

The `finetune-gpt-sovits.yml` playbook manages systemd units explicitly:

- **Stop** `raphael-tts` and `gpt-sovits-backend` to free unified memory
- **Run** `run_sage_finetune.py` async (1800s timeout, 15s poll) with `LD_LIBRARY_PATH` set for CUDA 12.6 aarch64 libs
- **Restart** both services with fine-tuned weights
- **Wait** for `gpt-sovits-backend` to open port **9880** (120s timeout)

### Data Flow

1. **Source audio** lives in `/opt/raphael-tts-dataset/isolated/` (UVR-separated vocal stems)
2. **Training clips** are trimmed to `/opt/raphael-tts-dataset/train_sage/wavs/`
3. **Checkpoints** land in `/opt/gpt-sovits/custom_weights/` (with backups in `backup_prev/`)
4. **Nightly eval** hits the backend at `127.0.0.1:9880`, compares MFCC embeddings, and logs to `/opt/raphael-tts-dataset/nightly_eval/`
5. **Inference** on `pi4-worker-01` serves synthesized audio on port **8880** for the Raphael HUD and voice pipeline

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:25 AM EST.*
