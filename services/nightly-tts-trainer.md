# Nightly TTS Trainer Service

## Overview

The Nightly TTS Trainer is an autonomous voice-model optimization pipeline running on the **orin-nano** host. Every night at 03:00, it retrains the GPT-SoVITS text-to-speech model on the latest dataset, evaluates the resulting voice quality against a set of benchmark prompts, and promotes the new weights into production only if they pass quality checks. The entire system is deployed via Ansible and orchestrated by a systemd timer.

---

## 1. What Is Installed and Configured

| Component | Path / Location | Purpose |
|---|---|---|
| **Trainer script** | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` | Main Python script that drives the nightly retrain-and-evaluate cycle |
| **GPT-SoVITS repo** | `/opt/gpt-sovits/repo/GPT_SoVITS` | The upstream TTS model codebase (v2) |
| **GPT-SoVITS venv** | `/opt/gpt-sovits/venv` | Python virtualenv with PyTorch, CUDA libs, and model dependencies |
| **Dataset venv** | `/opt/raphael-tts-dataset/venv` | Separate venv for data-prep tooling (librosa, etc.) |
| **Training data** | `/opt/raphael-tts-dataset/train_sage/wavs` | Isolated, trimmed WAV clips used as training corpus |
| **Custom weights** | `/opt/gpt-sovits/custom_weights` | Output directory for trained `.ckpt` (S1) and `.pth` (S2) model files |
| **Backup weights** | `/opt/gpt-sovits/custom_weights/backup_prev` | Previous production weights, kept for rollback |
| **Eval artifacts** | `/opt/raphael-tts-dataset/nightly_eval` | Benchmark WAVs, `state.json`, and `history.jsonl` |
| **Sudoers rule** | `/etc/sudoers.d/raphael-tts-train` | Grants user `maynard` passwordless `systemctl` control over two services only |
| **Systemd service** | `/etc/systemd/system/raphael-tts-nightly-train.service` | `oneshot` unit that runs the trainer script |
| **Systemd timer** | `raphael-tts-nightly-train.timer` | Fires the service daily at 03:00 |

---

## 2. What Each Service and Component Does

### The Training Pipeline (`autonomous_voice_optimizer.py`)

The script executes a multi-stage pipeline in a single run:

1. **State tracking** — Reads `state.json` to determine the current epoch count for both model stages (S1 and S2). Each night increments the epoch by one, enabling incremental fine-tuning rather than training from scratch.

2. **Audio preparation** — Raw isolated clips in `/opt/raphael-tts-dataset/isolated` are trimmed and normalized via `ffmpeg`: a high-pass filter at 80 Hz removes low-frequency rumble, silence is stripped from both ends using a −40 dB threshold, and the output is resampled to 32 kHz mono PCM S16LE. The resulting duration is measured and returned.

3. **S1 training (text-to-semantic)** — The script loads the upstream YAML config `s1longer-v2.yaml`, overrides key fields (epochs, batch size 2, precision `32-true`, save-every-epoch, pretrained checkpoint path, semantic/phoneme TSV paths), writes a custom `s1_raphael.yaml`, and invokes the GPT-SoVITS training entry point using the GPT-SoVITS venv. Output logs land in `logs_s1/`.

4. **S2 training (semantic-to-mel/VITS)** — Similarly, the S2 JSON config is loaded, overridden (epochs, batch size 2, `fp16_run: false`, GPU 0, pretrained S2G and S2D checkpoints, experiment directory, weight save directory), written as `s2_raphael.json`, and executed. Output logs land in `logs_s2/`.

5. **Evaluation** — After training, the script locates the latest S1 `.ckpt` and S2 `.pth` files by modification time. It writes a temporary `tts_infer.yaml` pointing to these weights plus the BERT and HuBERT base models. It then calls the GPT-SoVITS inference API on `127.0.0.1:9880` with three benchmark prompts, generating candidate WAVs. Each candidate is compared against a reference clip using an MFCC cosine-similarity metric (20 MFCCs, mean + std concatenated and L2-normalized).

6. **Promotion or rollback** — If the evaluation passes quality thresholds, the new weights are promoted to production. The script restarts the `gpt-sovits-backend` service (via `sudo systemctl start`) and waits 15 seconds for it to come up. If promotion fails, previous weights in `backup_prev` are restored.

7. **History logging** — Every run appends a JSON record to `history.jsonl` containing the timestamp, epoch counts for both stages, a `promoted` boolean, and any metrics produced during evaluation.

### Supporting Services

| Service | Role |
|---|---|
| **`gpt-sovits-backend`** | The live TTS inference server that serves synthesized speech using the current production weights. Started/restarted by the trainer after promotion. |
| **`raphael-tts`** | A companion service (likely the frontend or API layer) also managed by the trainer via sudo systemctl. |

### Sudoers Rule

The file `/etc/sudoers.d/raphael-tts-train` grants user `maynard` passwordless execution of exactly six commands: `start`, `stop`, and `restart` for both `gpt-sovits-backend` and `raphael-tts`. This is the minimum privilege needed for the trainer to cycle the inference services without exposing full root access.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` with `become: true` and performs four tasks in order:

1. **Cleanup** — Removes the deprecated `nightly_tts_trainer.py` from the train directory.
2. **Deploy script** — Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755`.
3. **Sudoers** — Writes the sudoers drop-in file with `visudo` validation to prevent syntax errors.
4. **Systemd unit** — Writes the `oneshot` service file with the full `LD_LIBRARY_PATH` covering NVIDIA CUDA shared libraries (cudss, cusparselt, CUDA 12.6, CUPTI) for the Orin Nano's ARM64 architecture. The `ExecStart` line invokes the GPT-SoVITS venv Python interpreter with the `-u` (unbuffered) flag.
5. **Timer activation** — Reloads the systemd daemon and enables/starts `raphael-tts-nightly-train.timer`.

### Data Flow Diagram

```
[isolated WAVs] ──ffmpeg──▶ [train_sage/wavs/]
                                    │
                                    ▼
                    ┌──── S1 Training (text→semantic) ────┐
                    │  config: s1_raphael.yaml            │
                    │  output: logs_s1/, .ckpt weights    │
                    └────────────────┬────────────────────┘
                                     ▼
                    ┌──── S2 Training (semantic→mel) ─────┐
                    │  config: s2_raphael.json            │
                    │  output: logs_s2/, .pth weights     │
                    └────────────────┬────────────────────┘
                                     ▼
                    ┌──── Evaluation (MFCC similarity) ───┐
                    │  prompts: BENCHMARK_PROMPTS[]       │
                    │  API: 127.0.0.1:9880               │
                    │  output: cand_*.wav, metrics       │
                    └────────────────┬────────────────────┘
                                     ▼
                         [Promote or Rollback]
                                     │
                                     ▼
                    [custom_weights/] ──▶ gpt-sovits-backend restart
                    [history.jsonl] ◀── run record appended
```

### Key Ports and Paths

| Item | Value |
|---|---|
| Inference API port | `9880` (localhost) |
| CUDA version | 12.6 (ARM64) |
| Python interpreters | `/opt/gpt-sovits/venv/bin/python3` (training + inference), `/opt/raphael-tts-dataset/venv/bin/python3` (data prep) |
| Experiment name | `raphael_sage` |
| Timer schedule | Daily at 03:00 |
| Service type | `oneshot` (runs to completion, not persistent) |

### Verified Reference Clips

The script maintains a hardcoded dictionary `VERIFIED_CLIPS` mapping clip IDs (e.g., `"0008"`, `"0009"`) to their exact expected transcriptions. These serve as ground-truth references for the MFCC evaluation, ensuring the model's output is compared against known-good audio rather than arbitrary samples.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:25 PM EST.*
