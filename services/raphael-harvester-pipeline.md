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

The source URLs are decoded from base64 at runtime and point to specific YouTube videos containing Great Sage dialogue episodes. The playbook targets `pi4-worker-01` by default (overridable via `target_worker`), runs with `become: true`, and uses the `maynard` user by default.

**Source URLs configured (base64-decoded):**

| Variable | Decoded URL |
|----------|-------------|
| `ep1_url_b64` | `youtube.com/watch?v=aNJeqk_J6xY` |
| `raphael_s2_clip_b64` | `youtube.com/watch?v=UQCQR5IYYqs=` |
| `ep2_url_b64` | `youtube.com/watch?v=kjgpvdc20Ow=` |
| `s1_full_url_b64` | `youtube.com/watch?v=O5PERIDGduY=` |

The harvester script also accepts a `--sources` argument pointing to a file of URLs (`SOURCES_FILE` default), allowing batch processing beyond the hardcoded variables.

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook runs on `orin-nano` and performs the heavy-lift audio processing:

1. **Deploys** `curate_refs.py` to `{{ dataset_root }}` (`/opt/raphael-tts-dataset/`) with mode `0755`, owned by `maynard`.
2. **Executes** the script via the curator virtual environment (`{{ curator_venv }}/bin/python3`).
3. **Displays** the top 5 curated Great Sage reference clips from stdout for immediate review.

The curation script performs vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription in sequence.

### Content Filter (`filter_pure_sage.py`)

This script operates on three directories under `/opt/raphael-tts-dataset/`:

| Directory | Role |
|-----------|------|
| `raw/` | Input — raw harvested clips |
| `isolated/` | Intermediate — vocal-isolated stems |
| `pure_sage/` | Output — clips confirmed as Great Sage dialogue |

It uses two regex patterns to classify transcribed text:

- **`SAGE_START_RE`** — Matches lines beginning with Great Sage's characteristic phrases: *"notice", "answer", "confirmed", "understood", "report", "warning", "affirmative", "negative", "request confirmed", "acquisition", "analysis", "announcement", "unique skill", "extra skill", "skills", "attained", "creating", "deletion of data", "receiving thought", "judging from", "signs of life", "the magic of", "the energy has", "it appears"*.

- **`RIMURU_NOISE_RE`** — Rejects clips containing Rimuru's casual speech patterns: *"i'm", "i've", "i'll", "gonna", "wanna", "heck", "dude", "yeah", "hey", "whoa", "awesome", "slime", "baldi", "p-ha", "shabam"*, etc.

A clip passes the filter only if it matches `SAGE_START_RE` at the beginning **and** does not match `RIMURU_NOISE_RE` anywhere. The script uses `numpy` for audio analysis and `wave` for WAV file handling, with a `transcribe_words()` function for speech recognition on each clip.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that targets `orin-nano`, fetches `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` on the control node, and makes them available for code review without SSH-ing into the worker.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                │
│                                                                 │
│  deploy_raphael_harvester.yml ──► pi4-worker-01 (Alpine)       │
│  curate-raphael-refs.yml ──────► orin-nano                     │
│  inspect-tts-env.yml ──────────► orin-nano (fetch only)        │
└─────────────────────────────────────────────────────────────────┘
```

1. **Stage 1 — Harvest:** `deploy_raphael_harvester.yml` pushes the harvester script to `pi4-worker-01` at `/opt/raphael-tts/`. Running the script downloads YouTube audio and produces silence-delimited clips in `/opt/raphael-tts/dataset/`.

2. **Stage 2 — Curation:** `curate-raphael-refs.yml` deploys `curate_refs.py` to `orin-nano` and executes it. The script processes raw audio through isolation, denoising, normalization (to 32 kHz), and STT transcription, producing curated reference clips.

3. **Stage 3 — Filtering:** `filter_pure_sage.py` runs on `orin-nano`, reading from `raw/` and `isolated/`, writing confirmed Great Sage clips to `pure_sage/`.

4. **Inspection:** `inspect-tts-env.yml` pulls scripts back to the control node for review at any time.

### Key Configuration Details

| Setting | Value | Notes |
|---------|-------|-------|
| Harvester target host | `pi4-worker-01` | Overridable via `target_worker` var |
| Curation target host | `orin-nano` | Hardcoded in playbook |
| Privilege escalation | `become: true` (harvester), `become: false` (curation execution) | Curation runs as `maynard` |
| Audio output sample rate | 32 kHz | Applied during normalization |
| Silence threshold | −26.0 dB | Configurable via `--noise-db` |
| Clip length bounds | 1.8 s – 11.0 s | Configurable via `--min-len` / `--max-len` |
| File ownership | `maynard:maynard` | Applied to deployed scripts |
| Script permissions | `0755` | Executable by all |

### Data Flow Summary

```
YouTube URLs (base64 vars)
        │
        ▼
  pi4-worker-01: /opt/raphael-tts/dataset/   ← raw sliced clips
        │
        │  (transfer to orin-nano)
        ▼
  orin-nano: /opt/raphael-tts-dataset/raw/
        │
        ▼
  curate_refs.py → isolation → denoise → normalize (32kHz) → STT
        │
        ▼
  orin-nano: /opt/raphael-tts-dataset/isolated/
        │
        ▼
  filter_pure_sage.py (regex gate)
        │
        ▼
  orin-nano: /opt/raphael-tts-dataset/pure_sage/   ← final training set
```

The pipeline is entirely playbook-driven — no cron jobs or systemd timers are referenced in the available configuration. Each stage is invoked manually or via scheduled Ansible runs from the control node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:37 UTC.*
