# Raphael Harvester Pipeline – Data Collection and Curation Flow

## Overview

The Raphael Harvester Pipeline is an automated, multi-stage system for collecting, isolating, curating, and preparing audio samples of the "Great Sage" character voice for use as training data in a Piper TTS (text-to-speech) model. The pipeline spans multiple hosts in the homelab and is orchestrated entirely through Ansible playbooks stored in the `homelab-iac` repository.

---

## 1. What Is Installed and Configured

| Component | Host | Path | Purpose |
|-----------|------|------|---------|
| Harvester & Slicer | `pi4-worker-01` (Alpine) | `/opt/raphael-tts/` | Downloads source audio and slices it into silence-delimited clips |
| Dataset directory | `pi4-worker-01` | `/opt/raphael-tts/dataset/` | Stores harvested raw audio clips |
| Curation scripts | `orin-nano` | `/opt/raphael-tts-dataset/` | Vocal isolation, denoising, normalization, transcription |
| `curate_refs.py` | `orin-nano` | `/opt/raphael-tts-dataset/curate_refs.py` | Full curation pipeline (isolation → denoise → normalize → STT) |
| `filter_pure_sage.py` | `orin-nano` | `/opt/raphael-tts-dataset/filter_pure_sage.py` | Regex-based content filter to isolate Great Sage dialogue |
| Curator venv | `orin-nano` | `{{ curator_venv }}` | Python virtual environment with audio/ML dependencies |
| Inspection playbook | Control node | `homelab-iac/inspect-tts-env.yml` | Fetches scripts from orin-nano for review |

---

## 2. What Each Service/Component Does

### Harvester & Slicer (`deploy_raphael_harvester.yml`)

This playbook deploys a batch audio harvester to the Alpine-based Raspberry Pi 4 worker. It:

- **Downloads** source audio from YouTube URLs (stored as base64-encoded strings in playbook variables)
- **Silence-slices** the downloaded audio into individual clips suitable for TTS training
- Configures slicing parameters via CLI arguments:
  - `--noise-db` (default `-26.0`): Threshold in dB for detecting silence vs. speech
  - `--min-silence` (default `0.30`): Minimum silence duration in seconds to trigger a cut
  - `--min-len` (default `1.8`): Minimum clip length in seconds (discards shorter fragments)
  - `--max-len` (default `11.0`): Maximum clip length in seconds (splits longer segments)

The source URLs are decoded from base64 at runtime and point to specific YouTube videos containing Great Sage dialogue episodes. The playbook targets `pi4-worker-01` by default (overridable via `target_worker`), runs with `become: true` for root-level access, and uses the `maynard` user as the default owner.

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook runs on `orin-nano` and performs the heavy-lift audio processing:

- **Deploys** `curate_refs.py` to the dataset root with executable permissions (`0755`, owned by `maynard`)
- **Executes** the curation script using the dedicated curator virtual environment (`{{ curator_venv }}/bin/python3`)
- The script performs vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription in sequence
- **Displays** the top 5 curated Great Sage reference clips via `ansible.builtin.debug` after completion

The playbook runs with `become: false`, meaning it operates under the unprivileged `maynard` user—appropriate since all work happens in user-space paths.

### Content Filter (`filter_pure_sage.py`)

This Python script acts as a quality gate between raw harvested audio and the final training set. It uses two compiled regular expressions:

- **`SAGE_START_RE`** — matches transcripts that begin with canonical Great Sage phrases: *"notice"*, *"answer"*, *"confirmed"*, *"understood"*, *"report"*, *"warning"*, *"affirmative"*, *"unique skill"*, *"acquisition"*, *"analysis"*, *"announcement"*, and others. These are the characteristic speech patterns of the Great Sage character.
- **`RIMURU_NOISE_RE`** — matches transcripts containing casual/human speech markers: *"i'm"*, *"gonna"*, *"wanna"*, *"dude"*, *"slime"*, *"awesome"*, *"heck"*, and similar colloquialisms that indicate non-Great-Sage dialogue or narration bleed.

The script reads from `/opt/raphael-tts-dataset/raw`, processes through `/opt/raphael-tts-dataset/isolated`, and outputs clean clips to `/opt/raphael-tts-dataset/pure_sage`. It uses `numpy` for audio analysis and `wave` for WAV file handling, with a `transcribe_words()` function for speech-to-text evaluation of each clip.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that targets `orin-nano` with `gather_facts: false` for speed. It uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` on the control node. This enables offline review of the curation logic without SSH-ing into the worker.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                    │
│                                                                     │
│  deploy_raphael_harvester.yml ──► pi4-worker-01 (Alpine)           │
│  curate-raphael-refs.yml ──────► orin-nano                         │
│  inspect-tts-env.yml ──────────► orin-nano (fetch only)            │
└─────────────────────────────────────────────────────────────────────┘
```

### Data Flow

| Stage | Host | Input | Output |
|-------|------|-------|--------|
| 1. Harvest & Slice | `pi4-worker-01` | YouTube URLs (base64-decoded) | Raw sliced clips in `/opt/raphael-tts/dataset/` |
| 2. Curation | `orin-nano` | Raw clips | Isolated, denoised, normalized 32 kHz WAVs + transcripts |
| 3. Filtering | `orin-nano` | `/opt/raphael-tts-dataset/raw` | Clean Great Sage clips in `/opt/raphael-tts-dataset/pure_sage` |

### Key Configuration Details

- **Ownership**: All deployed files are owned by `maynard:maynard`
- **Privilege escalation**: Harvester playbook uses `become: true` (root needed for `/opt/` writes on Alpine); curation playbook uses `become: false` (user-space operations only)
- **Source URLs**: Four episodes/clips are configured as base64-encoded variables (`ep1_url_b64`, `ep2_url_b64`, `raphael_s2_clip_b64`, `s1_full_url_b64`), decoded at runtime by the harvester script
- **Audio target**: Piper TTS expects 32 kHz normalized WAV files—the curation pipeline enforces this as a hard requirement
- **No systemd units or network ports**: The pipeline is entirely batch-oriented, invoked via Ansible playbooks on demand rather than running as persistent services

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:40 UTC.*
