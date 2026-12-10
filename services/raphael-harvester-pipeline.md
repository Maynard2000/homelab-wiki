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

The `deploy_raphael_harvester.yml` playbook deploys a Python script (`harvest_dataset.py`) and supporting infrastructure to the Alpine-based worker node. Its job:

- **Download** source audio from YouTube using base64-encoded URLs stored in playbook variables (decoded at runtime to avoid plaintext exposure in the repo).
- **Slice** long recordings into individual clips using ffmpeg silence detection, guided by the time-range manifest in `sources.txt`.
- **Stage** each clip into `/opt/raphael-tts/dataset/` for downstream curation.

The `sources.txt` manifest maps each source identifier (e.g., `EP1_URL`, `S2_CLIP`, `EP2_URL`, `S1_FULL`) to one or more `MM:SS` time ranges. The harvester reads this file, downloads each source, and cuts only the specified segments.

### Curation Pipeline (`orin-nano`)

The `curate-raphael-refs.yml` playbook deploys and executes the curation pipeline on `orin-nano`:

- **Deploy** `curate_refs.py` from the repo's `files/` directory to the dataset root.
- **Run** vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription via a dedicated Python virtual environment (`curator_venv`).
- **Display** the top 5 curated Great Sage reference clips in the playbook output for immediate review.

The curation script (`curate_refs.py`) is the heavy lifter — it takes raw harvested clips and produces clean, normalized, transcribed audio samples ready for Piper TTS training.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
Control Node
  │
  ├─▶ deploy_raphael_harvester.yml ──▶ worker-01
  │     • Creates /opt/raphael-tts/ dirs
  │     • Writes sources.txt manifest
  │     • Copies harvest_dataset.py (mode 0755)
  │     • All files owned by raphael_user (maynard)
  │
  └─▶ curate-raphael-refs.yml ──▶ orin-nano
        • Copies curate_refs.py from files/
        • Runs via curator_venv/bin/python3
        • Outputs top-5 curated clips
```

### Playbook Variables and Secrets

Source URLs are stored as base64-encoded strings in playbook vars (e.g., `ep1_url_b64`, `raphael_s2_clip_b64`). These are decoded at runtime inside the `sources.txt` heredoc, keeping plaintext YouTube URLs out of the Git history.

### Data Flow Summary

1. **Harvest** — `harvest_dataset.py` on `worker-01` downloads and slices raw audio into `/opt/raphael-tts/dataset/`.
2. **Transfer** — Raw clips are made available to `orin-nano` (via shared storage or manual sync).
3. **Curate** — `curate_refs.py` on `orin-nano` isolates vocals, denoises, normalizes to 32 kHz, and transcribes each clip.
4. **Review** — Playbook output surfaces the top 5 reference clips for manual inspection before feeding into Piper TTS training.

### Ownership and Permissions

All deployed files on both hosts are owned by user `maynard` (the default `ansible_user`). Scripts are deployed with `0755` permissions. The harvester playbook runs with `become: true` for directory creation; the curation playbook runs as the unprivileged user (`become: false`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:24 AM EST.*
