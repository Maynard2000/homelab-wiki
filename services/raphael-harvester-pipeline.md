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
| `--min-silence` | `0.30` | Minimum silence duration (seconds) to count as a clip boundary |
| `--min-len` | `1.8` | Minimum clip length in seconds (discard shorter clips) |
| `--max-len` | `11.0` | Maximum clip length in seconds (discard longer clips) |
| `--sources` | `SOURCES_FILE` | Path to a file containing source URLs |

The script parses the sources file, extracts URLs, downloads audio, and applies silence-based segmentation to produce clean, individually usable speech clips.

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook runs on `orin-nano` and performs the heavy-lift audio processing:

1. **Deploys** `curate_refs.py` from the `homelab-iac/files/` directory to `/opt/raphael-tts-dataset/curate_refs.py` (owned by `maynard`, mode `0755`)
2. **Executes** the script using the curator virtual environment's Python interpreter
3. **Displays** the top 5 curated Great Sage reference clips from stdout

The curation script performs vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription in a single pass.

### Content Filter (`filter_pure_sage.py`)

This script applies regex-based filtering to separate Great Sage dialogue from other character speech (primarily Rimuru). It uses two opposing regex patterns:

**Great Sage inclusion patterns** (`SAGE_START_RE`): Matches lines beginning with formal, system-like phrases such as `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `acquisition`, `analysis`, `unique skill`, `extra skill`, `attained`, `deletion of data`, `receiving thought`, `signs of life`, and similar.

**Rimuru noise exclusion patterns** (`RIMURU_NOISE_RE`): Rejects clips containing casual speech markers like `i'm`, `gonna`, `wanna`, `dude`, `slime`, `heck`, `awesome`, `freaking`, and other informal language.

The script reads from `/opt/raphael-tts-dataset/raw`, writes isolated audio to `/opt/raphael-tts-dataset/isolated`, and places final pure-Sage clips into `/opt/raphael-tts-dataset/pure_sage`. It uses `numpy` for audio analysis and `wave` for WAV file handling, with `subprocess` for transcription.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that runs from the control node against `orin-nano`. It fetches `curate_refs.py` and `filter_pure_sage.py` to `/tmp/orin-tts-inspect/` for offline review without modifying the target host.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
Control Node (homelab-iac repo)
    │
    ├─▶ deploy_raphael_harvester.yml ──▶ pi4-worker-01 (Alpine)
    │       • become: true (root)
    │       • Creates /opt/raphael-tts/ and /opt/raphael-tts/dataset/
    │       • Deploys harvester script with embedded base64 URLs
    │       • Runs harvester to download + slice audio
    │
    ├─▶ curate-raphael-refs.yml ──▶ orin-nano
    │       • become: false (runs as maynard)
    │       • Copies curate_refs.py to /opt/raphael-tts-dataset/
    │       • Executes via {{ curator_venv }}/bin/python3
    │       • Outputs top 5 reference clips
    │
    └─▶ inspect-tts-env.yml ──▶ orin-nano
            • gather_facts: false
            • Fetches scripts to /tmp/orin-tts-inspect/
```

### Data Flow Between Hosts

| Stage | Host | Input | Output |
|-------|------|-------|--------|
| Harvest & Slice | `pi4-worker-01` | YouTube URLs (base64-decoded) | Raw sliced clips in `/opt/raphael-tts/dataset/` |
| Curation | `orin-nano` | Raw audio in `/opt/raphael-tts-dataset/raw` | Isolated, denoised, normalized, transcribed clips |
| Filtering | `orin-nano` | Isolated clips in `/opt/raphael-tts-dataset/isolated` | Pure Great Sage clips in `/opt/raphael-tts-dataset/pure_sage` |

### Key Configuration Details

- **User context**: Both hosts use the `maynard` user account. The harvester playbook escalates to root (`become: true`) for directory creation and system-level operations. The curation playbook runs unprivileged (`become: false`).
- **Target host defaults**: The harvester defaults to `pi4-worker-01` via `{{ target_worker | default('pi4-worker-01') }}`. The curation and inspection playbooks target `orin-nano` explicitly.
- **No systemd units or network ports**: This pipeline is entirely batch-oriented—triggered manually or via scheduled Ansible runs. No daemons, no listening services, no port bindings.
- **Python dependencies**: The curator venv on `orin-nano` provides `numpy`, `wave`, `subprocess`, `re`, `json`, `shutil`, and `pathlib` (standard library) plus ML/audio packages for stem isolation and STT. The harvester on `pi4-worker-01` uses `argparse` and `pathlib` (standard library) for its slicing logic.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:50 PM EST.*
