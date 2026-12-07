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

### Source URLs (Base64-Encoded)

The harvester playbook stores YouTube URLs as base64-encoded strings in its variables, decoded at runtime:

| Variable | Decoded Target |
|----------|---------------|
| `ep1_url_b64` | `youtube.com/watch?v=aNJeqk_J6xY` |
| `raphael_s2_clip_b64` | `youtube.com/watch?v=UQCAR5IYYqs=` |
| `ep2_url_b64` | `youtube.com/watch?v=kjgpvdc20Ow=` |
| `s1_full_url_b64` | `youtube.com/watch?v=O5PERIDGduY=` |

---

## 2. What Each Service/Component Does

### Harvester & Slicer (`deploy_raphael_harvester.yml`)

This playbook deploys a batch audio harvester to the Alpine-based Raspberry Pi 4 worker. It:

- **Downloads** source audio from YouTube URLs (stored as base64-encoded strings in playbook variables)
- **Silence-slices** the downloaded audio into individual clips suitable for TTS training
- Configures slicing parameters via CLI arguments:

| Argument | Default | Meaning |
|----------|---------|---------|
| `--noise-db` | `-26.0` | Threshold in dB for detecting silence vs. speech |
| `--min-silence` | `0.30` | Minimum silence duration in seconds between clips |
| `--min-len` | `1.8` | Minimum clip length in seconds (discard shorter) |
| `--max-len` | `11.0` | Maximum clip length in seconds (discard longer) |
| `--sources` | `SOURCES_FILE` | Path to a file containing source URLs |

The script parses a sources file, downloads each URL, then applies silence detection to split continuous audio into discrete utterance-length clips. Clips shorter than 1.8 s or longer than 11 s are discarded as unsuitable for TTS training.

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook runs on `orin-nano` and performs the heavy-lift audio processing:

1. **Deploys** `curate_refs.py` from the `homelab-iac/files/` directory to `/opt/raphael-tts-dataset/curate_refs.py` (owned by `maynard`, mode `0755`)
2. **Executes** the script using the curator virtual environment (`{{ curator_venv }}/bin/python3`)
3. **Displays** the top 5 curated reference clips from stdout for quick verification

The curation script performs vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription in sequence.

### Content Filter (`filter_pure_sage.py`)

This script isolates only "Great Sage" dialogue from the broader audio dataset using two regex patterns:

- **`SAGE_START_RE`** — Matches utterances beginning with Great Sage's characteristic phrases: *notice, answer, confirmed, understood, report, warning, affirmative, negative, request confirmed, acquisition, analysis, announcement, unique skill, extra skill, skills, attained, creating, deletion of data, receiving thought, judging from, signs of life, the magic of, the energy has, it appears*
- **`RIMURU_NOISE_RE`** — Rejects clips containing casual/human speech markers: *i'm, i've, i'll, i'd, gonna, wanna, heck, crap, dude, yeah, hey, whoa, oh no, can't, don't, what'll, what's, awesome, freaking, slime, baldi, p-ha, shabam, uh-huh, huh*

The script operates across three directories:

| Directory | Path | Role |
|-----------|------|------|
| Raw | `/opt/raphael-tts-dataset/raw` | Input clips from harvester |
| Isolated | `/opt/raphael-tts-dataset/isolated` | Post vocal-isolation clips |
| Pure Sage | `/opt/raphael-tts-dataset/pure_sage` | Final filtered output |

It uses `numpy` for audio analysis, `wave` for WAV file handling, and `subprocess` for external tool invocation (likely STT).

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that runs from the control node against `orin-nano`. It fetches `curate_refs.py` and `filter_pure_sage.py` to `/tmp/orin-tts-inspect/` on the control node for offline review without SSH-ing into the worker.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                │
│                                                                 │
│  deploy_raphael_harvester.yml ──▶ pi4-worker-01 (Alpine)       │
│  curate-raphael-refs.yml ──────▶ orin-nano                     │
│  inspect-tts-env.yml ──────────▶ orin-nano (fetch only)        │
└─────────────────────────────────────────────────────────────────┘
```

### End-to-End Data Flow

1. **Harvest** — `deploy_raphael_harvester.yml` runs on `pi4-worker-01` with `become: true`. It downloads audio from four YouTube sources, silence-slices them, and deposits clips into `/opt/raphael-tts/dataset/`.

2. **Transfer** — Raw clips are moved to `orin-nano` at `/opt/raphael-tts-dataset/raw/` (implied by the filter script's `RAW_DIR` constant).

3. **Curation** — `curate-raphael-refs.yml` deploys and executes `curate_refs.py` on `orin-nano`, which isolates vocal stems, denoises, normalizes to 32 kHz, and transcribes each clip.

4. **Filtering** — `filter_pure_sage.py` reads from `/opt/raphael-tts-dataset/raw`, applies regex matching against transcriptions, and writes only Great Sage–appropriate clips to `/opt/raphael-tts-dataset/pure_sage/`.

5. **Inspection** — At any point, `inspect-tts-env.yml` can pull the current scripts from `orin-nano` to the control node for review.

### Key Configuration Details

| Detail | Value |
|--------|-------|
| Harvester user | `{{ ansible_user \| default('maynard') }}` |
| Harvester directory | `/opt/raphael-tts` |
| Curation dataset root | `/opt/raphael-tts-dataset` |
| Curation file ownership | `maynard:maynard` |
| Curation script permissions | `0755` (executable) |
| Target normalization rate | 32 kHz |
| Harvester target host | `pi4-worker-01` (default) |
| Curation target host | `orin-nano` |
| Inspection fetch destination | `/tmp/orin-tts-inspect/` |

### Ansible Playbook Relationships

| Playbook | Hosts | Become | Key Action |
|----------|-------|--------|------------|
| `deploy_raphael_harvester.yml` | `pi4-worker-01` | `true` | Deploy harvester script + run slicing |
| `curate-raphael-refs.yml` | `orin-nano` | `false` (for curation step) | Copy script, execute curation pipeline |
| `inspect-tts-env.yml` | `orin-nano` | not specified | Fetch scripts for review |

The pipeline is entirely file-driven — no systemd units, network ports, or persistent services are involved. Each stage is a one-shot batch process triggered by running the corresponding Ansible playbook. The separation of hosts (Pi 4 for lightweight harvesting, Orin Nano for GPU-accelerated curation) reflects the compute requirements: slicing is I/O-bound and lightweight, while vocal isolation and STT benefit from the Orin Nano's processing power.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:11 PM EST.*
