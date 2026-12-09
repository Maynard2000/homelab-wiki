# Raphael Harvester Service

## Overview

The **Raphael Harvester Service** is a batch data-collection pipeline deployed on the homelab's Alpine worker node. Its job is to download specific segments from YouTube videos, slice them into individual WAV clips using silence detection, and stage them as a training dataset for the Raphael Piper TTS voice model. It is entirely provisioned and managed through an Ansible playbook—no manual setup is required on the worker.

---

## 1. What Is Installed & Configured

| Component | Path / Location | Purpose |
|---|---|---|
| **Ansible Playbook** | `homelab-iac/playbooks/deploy_raphael_harvester.yml` | Orchestrates the entire deployment |
| **Dataset Directory** | `/opt/raphael-tts/dataset/` | Root staging area for all dataset artifacts |
| **Raw Audio Dir** | `/opt/raphael-tts/dataset/raw/` | Intermediate storage for downloaded raw audio |
| **WAV Output Dir** | `/opt/raphael-tts/dataset/wavs/` | Final sliced WAV clips ready for TTS training |
| **Sources Manifest** | `/opt/raphael-tts/dataset/sources.txt` | Maps YouTube URLs to specific time ranges |
| **Harvester Script** | `/opt/raphael-tts/scripts/harvest_dataset.py` | Python script that parses sources, downloads, and slices audio |
| **Done Log** | `/opt/raphael-tts/dataset/.sliced_raw.log` | Tracks which raw segments have already been processed |

All files and directories are owned by `raphael_user` (defaults to `maynard`, the Ansible user) with `0755` permissions.

---

## 2. What Each Component Does in Plain English

### `sources.txt` — The Source Manifest

This is a simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook populates it from four base64-encoded URL variables defined in the playbook's `vars` block:

- **`ep1_url_b64`** — Episode 1 of the English Dub series
- **`raphael_s2_clip_b64`** — Season 2 clip
- **`ep2_url_b64`** — Episode 2 of the English Dub series
- **`s1_full_url_b64`** — Full Season 1 episode

Each URL is decoded at deploy time via `base64 -d` and written into `sources.txt` with its associated time-range segments.

### `harvest_dataset.py` — The Batch Harvester & Slicer

This Python script is the workhorse. It performs three jobs in sequence:

1. **Parse sources** — Reads `sources.txt`, skipping comments and blank lines, and builds a list of `(url, [time_ranges])` tuples.
2. **Download raw audio** — For each URL, downloads the audio segment using `yt-dlp` (invoked via `subprocess`), saving intermediate files into `/opt/raphael-tts/dataset/raw/`.
3. **Slice into WAV clips** — Uses `ffmpeg` silence detection to cut each raw segment into individual speech clips, writing numbered files (`raphael_001.wav`, `raphael_002.wav`, …) into `/opt/raphael-tts/dataset/wavs/`.

The script is **incremental**: it maintains a done log (`.sliced_raw.log`) so that re-running it skips segments that have already been processed. It also auto-detects the next clip index by scanning existing `raphael_*.wav` files, ensuring no filename collisions.

### `.sliced_raw.log` — The Idempotency Guard

A simple text log that records which raw segments have already been sliced. This makes the pipeline safe to re-run after adding new entries to `sources.txt` without re-downloading or re-processing existing data.

---

## 3. How It Is Deployed & Wired Together

### Deployment Target

The playbook targets the Alpine worker node:

| Node | Role |
|---|---|
| `pi4-worker-01` | Alpine worker (default target) |

The target is configurable via the `target_worker` variable, defaulting to `pi4-worker-01`.

### Ansible Playbook Flow

The playbook `deploy_raphael_harvester.yml` executes four tasks in order:

1. **Create directories** — Uses `ansible.builtin.file` with a loop to create `dataset/`, `dataset/raw/`, and `dataset/wavs/` with correct ownership and `0755` permissions.
2. **Populate `sources.txt`** — Decodes the four base64 URL variables, writes them into `sources.txt` via a heredoc, and sets ownership.
3. **Deploy `harvest_dataset.py`** — Uses `ansible.builtin.copy` to write the full Python script inline into `/opt/raphael-tts/scripts/`, making it executable (`0755`).

### Data Flow

```
sources.txt  ──►  harvest_dataset.py  ──►  raw/  ──►  wavs/
(URLs + ranges)    (yt-dlp download)       (intermediate)  (final clips)
                        │
                        ▼
                   .sliced_raw.log
                   (idempotency tracking)
```

### Key Variables

| Variable | Default |
|---|---|
| `target_worker` | `pi4-worker-01` |
| `raphael_user` | `maynard` (from `ansible_user`) |
| `raphael_dir` | `/opt/raphael-tts` |
| `dataset_dir` | `/opt/raphael-tts/dataset` |

### No Systemd Unit or Cron

The harvester is **not** scheduled as a systemd service or cron job. It is designed to be run manually (or invoked by an operator) after the playbook deploys it. This keeps it under human control—useful since the source URLs and time ranges may need manual curation before each batch run.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:11 PM EST.*
