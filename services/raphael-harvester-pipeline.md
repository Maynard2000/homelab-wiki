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

The `deploy_raphael_harvester.yml` playbook targets `worker-01` (default via `target_worker` variable) and runs with `become: true`. It performs two major tasks:

1. **Source manifest generation** — Writes a `sources.txt` file containing base64-encoded YouTube URLs paired with precise MM:SS time ranges. Each line maps a source video to one or more clip windows (e.g., `00:03:25-00:04:45,00:05:24-00:05:50`). The URLs are stored base64-encoded in Ansible vars (`ep1_url_b64`, `raphael_s2_clip_b64`) and decoded at deploy time.

2. **Harvester script deployment** — Copies `harvest_dataset.py` into `/opt/raphael-tts/scripts/`. This Python script uses `argparse`, `subprocess`, and `pathlib` to:
   - Read `sources.txt` incrementally (skipping already-harvested clips)
   - Download source audio via ffmpeg
   - Slice clips at the specified time ranges using ffmpeg silence detection
   - Output individual WAV files into `dataset_dir`

All files are owned by `{{ raphael_user }}` (defaults to `ansible_user`, typically `maynard`).

### Curation Pipeline (`orin-nano`)

The `curate-raphael-refs.yml` playbook runs on `orin-nano` and executes a four-stage audio curation process:

- **Vocal stem isolation** — Separates voice from background music/noise
- **Denoising** — Removes residual artifacts
- **32 kHz normalization** — Standardizes sample rate and amplitude for TTS training consistency
- **STT transcription** — Runs speech-to-text to generate reference transcripts

The playbook deploys `curate_refs.py` from the repo's `files/` directory, then executes it inside a dedicated virtual environment (`{{ curator_venv }}/bin/python3`). It runs as the unprivileged user (`become: false`) and displays the top 5 curated Great Sage reference clips on completion.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

```
Control Node
  │
  ├─► deploy_raphael_harvester.yml ──► worker-01
  │     • become: true
  │     • Writes sources.txt manifest
  │     • Deploys harvest_dataset.py
  │
  └─► curate-raphael-refs.yml ──► orin-nano
        • become: false
        • Deploys curate_refs.py from files/
        • Runs curation in curator_venv
```

### Data Flow

1. **Source audio** is identified by YouTube URLs (base64-encoded in playbook vars) with hand-curated MM:SS ranges targeting Great Sage dialogue.
2. **`harvest_dataset.py`** on `worker-01` downloads and slices these into individual clips stored in `/opt/raphael-tts/dataset/`.
3. **Clips are transferred** to `orin-nano` (or accessed via shared storage) for curation.
4. **`curate_refs.py`** on `orin-nano` processes raw clips through isolation → denoise → normalize → transcribe, producing clean reference samples ready for Piper TTS fine-tuning.

### Key Variables

| Variable | Default | Role |
|----------|---------|------|
| `target_worker` | `worker-01` | Ansible host pattern |
| `raphael_user` | `maynard` | File ownership |
| `raphael_dir` | `/opt/raphael-tts` | Working root |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Clip output |
| `dataset_root` | `/opt/raphael-tts-dataset` | Curation workspace |
| `curator_venv` | (defined in inventory) | Python venv for curation |

### Recent Pipeline-Adjacent Changes

- **`da25942`** — Renamed `pi4-worker-01` → `worker-01` across inventory, telemetry, and triage configs.
- **`5bd72a6`** — Wired a 180-second background hang-watchdog into task heartbeats; if a harvester run stalls, the watchdog triggers a ticket.
- **`e6c5a74` / `3aa41d3`** — Added `reset_sandbox` tool (immutable overlayroot reset) with confirmation gate, ensuring a clean slate between pipeline runs if needed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:38 PM EST.*
