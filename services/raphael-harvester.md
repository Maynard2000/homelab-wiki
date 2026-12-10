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
- **`raphael_s2_clip_b64`** — Season 2 clip featuring Raphael
- **`ep2_url_b64`** — Episode 2 of the English Dub series
- **`s1_full_url_b64`** — Full Season 1 episode

Each URL is decoded at deploy time via `base64 -d` and written into the manifest alongside its target time ranges. For example, Episode 1 contributes five short segments (e.g., `00:03:25–00:04:45`, `00:05:24–00:05:50`), while the Season 1 full episode contributes five longer segments spanning up to 12-minute windows.

### `harvest_dataset.py` — The Batch Harvester & Slicer

This is a self-contained Python 3 script with no external dependencies beyond `subprocess` (for calling `yt-dlp` and `ffmpeg`). It operates in three phases:

1. **Parse** — Reads `sources.txt`, skipping comments and blank lines, and builds a list of `(url, ranges)` tuples.
2. **Download & Slice** — For each range not yet recorded in `.sliced_raw.log`, it invokes `yt-dlp` to download the raw segment into `/opt/raphael-tts/dataset/raw/`, then uses `ffmpeg` with silence detection to split the raw audio into individual WAV clips.
3. **Index** — Each output clip is named `raphael_<N>.wav` where `<N>` is a monotonically increasing integer. The `next_clip_index()` function scans existing files in the `wavs/` directory to determine the next available number, ensuring no collisions across runs.

The `.sliced_raw.log` file acts as an idempotency guard: once a source range has been processed, it is logged and skipped on subsequent runs, making the pipeline safe to re-run incrementally.

---

## 3. How It Is Deployed & Wired Together

### Deployment Target

The playbook targets a single host defined by the `target_worker` variable, defaulting to `worker-01`.

| Node | Role |
|---|---|
| `worker-01` | Alpine worker — runs harvester |

### Playbook Execution Flow

The playbook runs with `become: true` (root privileges) and executes four tasks in sequence:

1. **Create directories** — A `file` task with a loop ensures `dataset/`, `dataset/raw/`, and `dataset/wavs/` all exist with correct ownership (`maynard:maynard`) and `0755` mode.
2. **Populate `sources.txt`** — A `shell` task decodes the four base64 URL variables, writes the manifest via a heredoc, and sets ownership.
3. **Deploy `harvest_dataset.py`** — A `copy` task writes the full Python script inline to `/opt/raphael-tts/scripts/harvest_dataset.py` with `0755` permissions.

### Data Flow

```
sources.txt  ──▶  harvest_dataset.py  ──▶  raw/  ──▶  wavs/
     │                    │                              │
  URL + ranges      yt-dlp + ffmpeg          raphael_N.wav clips
                    silence detection         (.sliced_raw.log tracks progress)
```

The pipeline is **pull-based and manual-trigger**: there is no systemd timer or cron job wired in the playbook. The operator runs the script on demand (`python3 /opt/raphael-tts/scripts/harvest_dataset.py`), and it incrementally processes any new or unprocessed entries from `sources.txt`. Output WAV clips in `/opt/raphael-tts/dataset/wavs/` are then available for ingestion into the Piper TTS training workflow.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:11 AM EST.*
