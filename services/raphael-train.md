# Raphael Train – Fine-Tuning Orchestrator

## Overview

Raphael Train is a multi-node voice-model fine-tuning pipeline that produces custom TTS (text-to-speech) voice models for the Raphael homelab assistant. It orchestrates two parallel training tracks across dedicated GPU hardware: a **Piper** voice pipeline on `z170n` (GTX 1080 Ti) and a **GPT-SoVITS v2** pipeline on `orin-nano` (Jetson Orin Nano). Both tracks are driven by Ansible playbooks from `homelab-iac`, use isolated Python virtual environments, and coordinate with running inference services to avoid GPU memory contention.

---

## 1. What Is Installed and Configured

### Hardware Targets

| Node (`IP`) | GPU | Role |
|---|---|---|
| `z170n` | NVIDIA GTX 1080 Ti | Piper voice training |
| `orin-nano` | Jetson Orin Nano | GPT-SoVITS v2 fine-tuning |
| `worker-01` | — | Dataset WAV source & curation |

### Directory Layout

| Path | Node | Purpose |
|---|---|---|
| `/opt/raphael-train/` | `z170n` | Root of Piper training pipeline |
| `/opt/raphael-train/.venv/` | `z170n` | Python virtualenv (ML/audio stack) |
| `/opt/raphael-train/piper/` | `z170n` | Cloned Piper repo (`master`) |
| `/opt/raphael-train/base_ckpt/` | `z170n` | Base checkpoint (`amy_medium.ckpt`) |
| `/opt/raphael-train/work/` | `z170n` | Working directory for training runs |
| `/opt/raphael-tts-dataset/` | `orin-nano` | Shared dataset root |
| `/opt/raphael-tts-dataset/isolated/` | `orin-nano` | UVR-isolated vocal stems |
| `/opt/raphael-tts-dataset/train_sage/` | `orin-nano` | Prepared clips, logs, lists |
| `/opt/gpt-sovits/repo/` | `orin-nano` | GPT-SoVITS source repository |
| `/opt/gpt-sovits/venv/` | `orin-nano` | Python virtualenv for GPT-SoVITS |
| `/opt/gpt-sovits/custom_weights/` | `orin-nano` | Fine-tuned model weights output |

---

## 2. What Each Service/Component Does

### Piper Training Pipeline (`z170n`)

The Piper track fine-tunes a pre-trained `en_US-amy-medium` voice model using transfer learning on a custom dataset. The Ansible playbook `deploy_raphael_train_z170n.yml` installs system dependencies (ffmpeg, espeak-ng, libsndfile), clones the Piper repository, and builds a full ML/audio stack inside an isolated virtualenv—including PyTorch Lightning, librosa, demucs, faster-whisper, and speechbrain. A custom Cython extension (`monotonic_align`) is compiled for the VITS alignment layer. A base checkpoint is downloaded from Hugging Face as the starting point for transfer learning. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU VRAM, then restarts it afterward.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The GPT-SoVITS track produces a character-accurate voice model for the "Great Sage" persona. The playbook `finetune-gpt-sovits.yml` stops the `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory, then runs `run_sage_finetune.py`. This script executes a five-phase pipeline:

- **Phase 1 – Audio Preparation:** UVR-isolated vocal stems are high-pass filtered, resampled to 32 kHz mono PCM, and assembled into a `train.list` manifest with clip IDs and transcript text.
- **Phase 2 – Feature Extraction:** Phonemes and BERT/HuBERT features are extracted using pre-trained Chinese-RoBERTa and Chinese-HuBERT models.
- **Phase 3 – SoVITS Fine-Tuning:** The S2G and S2D generator/discriminator models are fine-tuned in FP32 mode.
- **Phase 4 – GPT Fine-Tuning:** The S1 BERT-based text-to-semantic-token model is fine-tuned.
- **Phase 5 – Weight Export:** Final weights are saved to `/opt/gpt-sovits/custom_weights/`.

After training, the playbook restarts both inference services and waits for port **9880** to open (120-second timeout).

### Dataset Mining (`orin-nano`)

The `mine-sage-dataset.yml` playbook deploys and runs `mine_and_align_sage.py`, an autonomous script that mines audio clips from source material and produces strictly aligned transcripts for training. It uses a dedicated virtualenv at `/opt/raphael-tts-dataset/venv/`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks (IaC)

All deployment is Infrastructure as Code via Ansible playbooks in `homelab-iac`:

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 training run |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |

### Data Flow

1. **Dataset curation** on `worker-01` produces raw WAV files packaged as `raw_dataset.zip`.
2. **Piper track:** The zip is copied to `z170n`, unzipped, and fed into Piper's training loop against the `amy_medium` base checkpoint.
3. **GPT-SoVITS track:** `mine_and_align_sage.py` extracts and aligns Great Sage clips into `/opt/raphael-tts-dataset/isolated/`. The `run_sage_finetune.py` script then processes these stems through the five-phase pipeline.
4. **Inference restart:** After training, systemd services (`raphael-tts`, `gpt-sovits-backend`) restart with new weights on port **9880**.

### GPU Memory Coordination

Both nodes run inference services alongside training. The playbooks handle contention explicitly:

- **`z170n`:** `run_training.sh` stops `llama-server` before training, restarts it after.
- **`orin-nano`:** The playbook stops `raphael-tts` and `gpt-sovits-backend` via `ansible.builtin.systemd` before training begins, then restarts them afterward.

### Key Ports & Services

- **Port 9880** – GPT-SoVITS backend inference endpoint on `orin-nano` (waited on post-training).
- **Systemd units:** `raphael-tts`, `gpt-sovits-backend` (orin-nano), `llama-server` (z170n).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal—producing custom voice models for Raphael's spoken responses. |
| **IaC** | Infrastructure as Code | All training environments are provisioned via Ansible playbooks, ensuring reproducibility. |
| **UVR** | Universal Voice Remover | Isolates vocal stems from background music/audio for clean training data. |
| **BERT** | Bidirectional Encoder Representations from Transformers | Used in GPT-SoVITS

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:45 AM EST.*
