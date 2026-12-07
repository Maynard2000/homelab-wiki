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
- Reads a sources file (`SOURCES_FILE`) containing the list of URLs to harvest
- Runs as the `maynard` user with `become: true` for system-level operations

### Curation Pipeline (`curate-raphael-refs.yml`)

Deployed to `orin-nano`, this playbook handles the post-harvest quality pipeline:

- **Deploys** `curate_refs.py` from the `homelab-iac/files/` directory to `/opt/raphael-tts-dataset/curate_refs.py` with mode `0755`, owned by `maynard`
- **Executes** the curation script using the curator virtual environment (`{{ curator_venv }}/bin/python3`)
- The script performs four stages: vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription
- **Displays** the top 5 curated Great Sage reference clips via `ansible.builtin.debug`

### Content Filter (`filter_pure_sage.py`)

A Python script that uses regex matching to separate Great Sage dialogue from other character speech:

- **Sage inclusion patterns** (`SAGE_START_RE`): Matches lines beginning with formal, system-like phrases such as `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `request confirmed`, `acquisition`, `analysis`, `announcement`, `unique skill`, `extra skill`, `skills`, `attained`, `creating`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`
- **Noise exclusion patterns** (`RIMURU_NOISE_RE`): Rejects clips containing casual/human speech markers like `i'm`, `gonna`, `wanna`, `dude`, `yeah`, `slime`, `baldi`, `p-ha`, `shabam`, and similar informal expressions
- Operates across three directories on `orin-nano`:
  - `/opt/raphael-tts-dataset/raw` — raw harvested audio
  - `/opt/raphael-tts-dataset/isolated` — vocal-isolated clips
  - `/opt/raphael-tts-dataset/pure_sage` — final filtered clips containing only Great Sage dialogue
- Uses `numpy`, `wave`, and `subprocess` for audio processing and transcription

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that runs from the control node against `orin-nano`:

- Fetches `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` on the control node
- Uses `ansible.builtin.fetch` with `flat: true` for direct file retrieval
- Disables fact gathering (`gather_facts: false`) for speed

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
Control Node (homelab-iac repo)
    │
    ├─▶ deploy_raphael_harvester.yml ──▶ pi4-worker-01 (Alpine)
    │       Copies harvester script to /opt/raphael-tts/
    │       Decodes base64 URLs → sources file
    │       Runs harvester with slicing params
    │
    ├─▶ curate-raphael-refs.yml ──▶ orin-nano
    │       Copies curate_refs.py to /opt/raphael-tts-dataset/
    │       Executes via curator venv
    │       Outputs top 5 reference clips
    │
    └─▶ inspect-tts-env.yml ──▶ orin-nano
            Fetches scripts back to control node for review
```

### Data Flow

1. **Harvest** → `pi4-worker-01` downloads YouTube audio, silence-slices into clips, stores in `/opt/raphael-tts/dataset/`
2. **Transfer** → Raw clips move to `orin-nano` at `/opt/raphael-tts-dataset/raw/`
3. **Isolate & Clean** → `curate_refs.py` performs vocal stem isolation (output to `isolated/`), denoising, and 32 kHz normalization
4. **Transcribe** → Speech-to-text generates transcripts for each clip
5. **Filter** → `filter_pure_sage.py` applies regex rules to keep only Great Sage dialogue, writing final clips to `pure_sage/`
6. **Curate** → Top reference clips are selected and displayed for Piper TTS training

### Key Configuration Details

| Setting | Value | Context |
|---------|-------|---------|
| Harvester host | `pi4-worker-01` | Default target via `{{ target_worker }}` variable |
| Curation host | `orin-nano` | Hardcoded in inspection and curation playbooks |
| User | `maynard` | Owner of all deployed scripts and dataset directories |
| Harvester dir | `/opt/raphael-tts/` | Pi4 worker deployment root |
| Curation dir | `/opt/raphael-tts-dataset/` | Orin-nano dataset root |
| Normalization target | 32 kHz | Output sample rate for Piper compatibility |
| Silence threshold | −26.0 dB | Default noise floor for clip boundary detection |
| Clip length bounds | 1.8s – 11.0s | Minimum and maximum TTS training clip duration |

### Playbook Execution Notes

- All playbooks use `become: true` where system directories are written (`/opt/`)
- The curation script runs with `become: false` — it operates entirely within user-space under the curator venv
- The inspection playbook uses `gather_facts: false` to minimize overhead during quick reviews
- Source URLs are base64-encoded in playbook variables to avoid plaintext storage in the repository

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:45 AM EST.*
