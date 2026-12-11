# Raphael Harvester Pipeline – Data Collection and Curation Flow

## Overview

The Raphael Harvester Pipeline is an automated, multi-stage system for collecting, slicing, curating, and preparing audio samples of the "Great Sage" character voice for use as training data in a Piper TTS model. The pipeline spans two primary hosts in the homelab and is orchestrated entirely through Ansible playbooks stored in the `homelab-iac` repository.

---

## 1. What Is Installed and Configured

| Component | Host | Purpose |
|---------|------|---------|
| Harvester & Slicer | `worker-01` | Downloads source audio, slices into clips |
| Dataset directory | `worker-01` | Stores harvested raw audio clips |
| Curation scripts | `orin-nano` | Isolation, denoising, normalization, STT |
| Inspection playbook | Control node | Fetches scripts from orin-nano for review |

> **Note:** The worker node was renamed from `pi4-worker-01` to `worker-01` (commit `da25942`). All inventory references, telemetry metadata, and triage configs now use the new name.

**Key paths on `worker-01`:**

- `/opt/raphael-tts/` — root working directory (`raphael_dir`)
- `/opt/raphael-tts/dataset/` — staging area for raw audio clips (`dataset_dir`)
- `/opt/raphael-tts/dataset/sources.txt` — manifest of source URLs and MM:SS time ranges
- `/opt/raphael-tts/scripts/harvest_dataset.py` — incremental batch harvester and ffmpeg silence-slicer script

**Key paths on `orin-nano`:**

- `/opt/raphael-tts-dataset/` — curation workspace (`dataset_root`)
- `/opt/raphael-tts-dataset/curate_refs.py` — full curation pipeline (deployed from `files/curate_refs.py`)
- `/opt/raphael-tts-dataset/filter_pure_sage.py` — regex filter for Great Sage dialogue

---

## 2. What Each Service Does (Plain English)

### Harvester & Slicer (`worker-01`)

The harvester reads `sources.txt`, which maps each source URL to one or more `MM:SS` time ranges. For every entry it:

1. **Downloads** the source audio/video from the listed URL (YouTube sources are stored base64-encoded in the playbook variables for obfuscation).
2. **Slices** the audio into individual clips using ffmpeg's silence-detection filter, cutting only within the specified time windows.
3. **Writes** each clip into `/opt/raphael-tts/dataset/` as a numbered WAV file ready for curation.

The script (`harvest_dataset.py`) is idempotent — it skips clips that already exist, making it safe to re-run incrementally as new sources are added.

### Curation Pipeline (`orin-nano`)

Once raw clips land on disk, the curation playbook (`curate-raphael-refs.yml`) runs on `orin-nano`, which has the GPU/CPU headroom for heavier audio processing. It executes `curate_refs.py` inside a dedicated virtualenv (`curator_venv`) and performs four stages:

- **Vocal stem isolation** — separates the voice track from background music/SFX using source separation.
- **Denoising** — removes residual noise floor.
- **32 kHz normalization** — resamples and normalizes loudness to a consistent target for TTS training.
- **STT transcription** — runs speech-to-text to produce reference transcripts paired with each clip.

The playbook then displays the top 5 curated Great Sage reference clips so the operator can spot-check quality before committing them to the training set.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target Host | Role |
|----------|-------------|------|
| `deploy_raphael_harvester.yml` | `worker-01` | Deploys harvester scripts & sources manifest |
| `curate-raphael-refs.yml` | `orin-nano` | Runs curation pipeline |

### Deployment Flow

1. **`deploy_raphael_harvester.yml`** targets `worker-01` (default via `target_worker` variable). It:
   - Creates `/opt/raphael-tts/dataset/` and writes `sources.txt` with the URL-to-timerange manifest.
   - Copies `harvest_dataset.py` into `/opt/raphael-tts/scripts/` with mode `0755`, owned by `maynard`.
   - Source URLs are stored as base64-encoded variables (`ep1_url_b64`, `raphael_s2_clip_b64`) and decoded at runtime.

2. **`curate-raphael-refs.yml`** targets `orin-nano`. It:
   - Copies `curate_refs.py` from the repo's `files/` directory into `{{ dataset_root }}`.
   - Executes the script via `{{ curator_venv }}/bin/python3` (no `become` — runs as `maynard`).
   - Registers stdout and displays the top 5 curated clips for review.

### Data Flow Summary

```
sources.txt (URLs + time ranges)
        │
        ▼
  harvest_dataset.py  ──►  /opt/raphael-tts/dataset/*.wav
        (worker-01)
        │
        │  (manual or scheduled transfer)
        ▼
  curate_refs.py  ──►  curated clips + transcripts
        (orin-nano)
```

### Key Variables

- `raphael_user` / `maynard` — file ownership on both hosts
- `curator_venv` — Python virtualenv path on `orin-nano` for curation dependencies
- `target_worker` — allows overriding the harvester target host (defaults to `worker-01`)

### Recent Changes

- Commit `da25942` renamed `pi4-worker-01` → `worker-01` across inventory, telemetry, and triage configs.
- The 180-second hang-watchdog (commit `5bd72a6`) monitors task heartbeats, ensuring long-running harvest or curation jobs are flagged if they stall.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:50 PM EST.*
