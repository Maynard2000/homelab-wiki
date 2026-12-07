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
  - `--noise-db` (default `-26.0`): Threshold in dB for detecting silence vs. speech
  - `--min-silence` (default `0.30`): Minimum silence duration in seconds between clips
  - `--min-len` (default `1.8`): Minimum clip length in seconds
  - `--max-len` (default `11.0`): Maximum clip length in seconds
- Reads a sources file (`--sources`) containing the list of URLs to harvest

The playbook runs with `become: true` (root privileges) and targets `pi4-worker-01` by default. The user context defaults to `maynard`.

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook deploys and executes the full curation pipeline on `orin-nano`:

1. **Deploys** `curate_refs.py` from the `homelab-iac/files/` directory to `/opt/raphael-tts-dataset/curate_refs.py` with executable permissions (`0755`, owned by `maynard`)
2. **Runs** the script using the curator virtual environment's Python interpreter (`{{ curator_venv }}/bin/python3`)
3. **Captures** output and displays the top 5 curated Great Sage reference clips

The curation script performs vocal stem isolation, denoising, 32kHz normalization, and speech-to-text transcription in a single pass.

### Content Filter (`filter_pure_sage.py`)

This Python script performs regex-based filtering to isolate clips where the Great Sage character is speaking, as opposed to the protagonist Rimuru. It uses two opposing regex patterns:

- **`SAGE_START_RE`** — Matches Great Sage dialogue starters: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `request confirmed`, `acquisition`, `analysis`, `announcement`, `unique skill`, `extra skill`, `skills`, `attained`, `creating`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`
- **`RIMURU_NOISE_RE`** — Matches Rimuru/casual speech patterns to exclude: `i'm`, `i've`, `i'll`, `i'd`, `gonna`, `wanna`, `heck`, `crap`, `dude`, `yeah`, `hey`, `whoa`, `oh no`, `can't`, `don't`, `what'll`, `what's`, `awesome`, `freaking`, `slime`, `baldi`, `p-ha`, `shabam`, `uh-huh`, `huh`

The script operates across three directories on `orin-nano`:

| Directory | Path | Role |
|-----------|------|------|
| Raw | `/opt/raphael-tts-dataset/raw` | Input: unprocessed audio clips |
| Isolated | `/opt/raphael-tts-dataset/isolated` | Intermediate: vocal-isolated stems |
| Pure Sage | `/opt/raphael-tts-dataset/pure_sage` | Output: filtered Great Sage-only clips |

It uses `numpy`, `wave`, `subprocess`, and `shutil` for audio processing and file management, and includes a `transcribe_words()` function for speech-to-text analysis.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that runs from the control node against `orin-nano`. It fetches `curate_refs.py` and `filter_pure_sage.py` to `/tmp/orin-tts-inspect/` for offline review without modifying the target host.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    homelab-iac (Git repo)                        │
│                                                                 │
│  playbooks/deploy_raphael_harvester.yml                         │
│  playbooks/curate-raphael-refs.yml                              │
│  inspect-tts-env.yml                                            │
│  files/curate_refs.py                                           │
│  files/filter_pure_sage.py                                      │
└────────────────────────┬────────────────────────────────────────┘
                         │ ansible-playbook
                         ▼
```

### Host-Level Wiring

| Stage | Host | Mechanism | Details |
|-------|------|-----------|---------|
| 1. Harvester deploy | `pi4-worker-01` | `deploy_raphael_harvester.yml` | Copies harvester script to `/opt/raphael-tts/`, creates dataset dir, runs with slicing args |
| 2. Curation deploy | `orin-nano` | `curate-raphael-refs.yml` | Copies `curate_refs.py` via `ansible.builtin.copy`, then executes it with `become: false` |
| 3. Inspection | `orin-nano` | `inspect-tts-env.yml` | Fetches scripts to control node's `/tmp/` for review |

### Data Flow

1. **Source acquisition**: Harvester on `pi4-worker-01` downloads audio from YouTube (URLs decoded from base64 vars at runtime)
2. **Slicing**: Audio is split into clips between 1.8–11.0 seconds, using silence detection at −26 dB with a 0.30s minimum silence gap
3. **Transfer to curation host**: Raw clips land in `/opt/raphael-tts-dataset/raw` on `orin-nano`
4. **Curation**: `curate_refs.py` performs vocal isolation → denoising → 32kHz normalization → STT transcription
5. **Filtering**: `filter_pure_sage.py` applies regex matching against transcriptions to separate Great Sage dialogue from protagonist speech, outputting clean clips to `/opt/raphael-tts-dataset/pure_sage`
6. **Final output**: The `pure_sage` directory contains training-ready audio samples for Piper TTS model training

### Key Design Decisions

- **Base64 URL encoding** keeps source URLs out of plaintext in the repo (obfuscation, not security)
- **Two-host split** leverages the Pi 4's low power for bulk downloading/slicing while using the more capable Orin Nano for ML-heavy curation tasks
- **`become: false`** on the curation run ensures the Python process runs as `maynard` (not root), which is important for GPU access and venv permissions
- **Regex-based filtering** avoids the need for a trained classifier — the Great Sage's formulaic speech patterns are distinctive enough for reliable pattern matching

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:03 AM EST.*
