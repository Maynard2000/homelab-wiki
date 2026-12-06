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

The source URLs are decoded from base64 at runtime and point to specific YouTube videos containing Great Sage dialogue episodes.

### Curation Script (`curate_refs.py`)

Deployed to `orin-nano` via Ansible's `copy` module, this script performs the heavy-lift audio processing:

1. **Vocal stem isolation** – Separates the voice from background music/effects
2. **Denoising** – Removes residual noise from isolated vocals
3. **32kHz normalization** – Resamples and normalizes audio to a consistent sample rate
4. **STT transcription** – Runs speech-to-text to generate reference transcripts for each clip

The script is executed within a dedicated virtual environment (`curator_venv`) and outputs the top 5 curated reference clips for review.

### Pure Sage Filter (`filter_pure_sage.py`)

This is the content-quality gate. It uses two regex patterns to classify audio segments:

- **`SAGE_START_RE`** – Matches phrases characteristic of the Great Sage's formal, declarative speech style (e.g., "notice," "confirmed," "understood," "report," "unique skill," "acquisition")
- **`RIMURU_NOISE_RE`** – Matches casual/colloquial speech patterns that indicate non-Great-Sage dialogue (e.g., "gonna," "wanna," "dude," "slime," "heck")

Segments matching Sage patterns but *not* Rimuru noise patterns are promoted to the `pure_sage/` directory. The script works across three directories:

| Directory | Path | Role |
|-----------|------|------|
| Raw | `/opt/raphael-tts-dataset/raw` | Input – unprocessed clips |
| Isolated | `/opt/raphael-tts-dataset/isolated` | Intermediate – vocal-isolated clips |
| Pure Sage | `/opt/raphael-tts-dataset/pure_sage` | Output – filtered Great Sage-only clips |

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                │
│                                                                 │
│  deploy_raphael_harvester.yml ──► pi4-worker-01 (Alpine)       │
│  curate-raphael-refs.yml ──────► orin-nano                     │
│  inspect-tts-env.yml ──────────► orin-nano (fetch scripts back) │
└─────────────────────────────────────────────────────────────────┘
```

### Playbook Details

**`deploy_raphael_harvester.yml`**
- **Target:** `pi4-worker-01` (configurable via `target_worker` variable)
- **Privileges:** `become: true` (root)
- **User:** `maynard` (default)
- **Working directory:** `/opt/raphael-tts/`
- **Data flow:** YouTube → download → silence-slice → `/opt/raphael-tts/dataset/`

**`curate-raphael-refs.yml`**
- **Target:** `orin-nano`
- **Privileges:** `become: false` (runs as `maynard`)
- **Tasks:**
  1. Copies `curate_refs.py` from the repo's `files/` directory to `{{ dataset_root }}` with mode `0755`
  2. Executes the script using the curator virtual environment's Python
  3. Registers output and displays top 5 curated clips via debug

**`inspect-tts-env.yml`**
- **Target:** `orin-nano`
- **Purpose:** Pulls `curate_refs.py` and `filter_pure_sage.py` back to the control node at `/tmp/orin-tts-inspect/` for code review and version control
- **Method:** `ansible.builtin.fetch` with `flat: true`

### Data Flow Summary

```
YouTube Sources (base64-encoded URLs)
        │
        ▼
[pi4-worker-01] Harvester downloads & silence-slices
        │
        ▼
/opt/raphael-tts/dataset/  (raw clips)
        │
        ▼ (transfer to orin-nano)
/opt/raphael-tts-dataset/raw/
        │
        ▼ curate_refs.py
Vocal isolation → Denoising → 32kHz normalization → STT
        │
        ▼
/opt/raphael-tts-dataset/isolated/
        │
        ▼ filter_pure_sage.py
Regex classification (SAGE_START_RE vs RIMURU_NOISE_RE)
        │
        ▼
/opt/raphael-tts-dataset/pure_sage/  ──► Piper TTS training data
```

### Key Design Decisions

- **Split compute:** The Pi 4 handles lightweight downloading/slicing; the Orin Nano handles GPU-accelerated audio processing (isolation, STT)
- **Base64 URL encoding:** Source URLs are stored base64-encoded in the playbook, keeping them out of plaintext logs
- **Idempotent deployment:** Scripts are copied fresh on each run via `ansible.builtin.copy`, ensuring the deployed version always matches the repo
- **Inspection loop:** The `inspect-tts-env.yml` playbook enables bidirectional sync – scripts can be reviewed, updated in the repo, and redeployed

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:10 UTC.*
