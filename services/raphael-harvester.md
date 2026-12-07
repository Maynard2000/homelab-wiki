# Raphael Harvester Service

## Overview

The **Raphael Harvester Service** is a batch data-collection pipeline deployed on the homelab's Alpine worker node (`pi4-worker-01`). Its job is to download specific segments from YouTube videos, slice them into individual WAV clips using silence detection, and stage them as a training dataset for the Raphael Piper TTS voice model. It is entirely provisioned and managed through an Ansible playbook—no manual setup is required on the worker.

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
| **Done Log** | `/opt/raphael-tts/dataset/.sliced_raw.log` | Tracks which raw segments have already been processed (incremental runs) |

All files and directories are owned by the `raphael_user` (defaults to `maynard`, the Ansible user) with `0755` permissions.

---

## 2. What Each Component Does in Plain English

### `sources.txt` — The Source Manifest

This is a simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to pull. The playbook populates it with four sources:

| Source Variable | Content (decoded) | Time Ranges |
|---|---|---|
| `ep1_url_b64` | Episode 1 of the English dub | 5 segments (e.g., `00:03:25-00:04:45`, `00:09:40-00:11:45`, etc.) |
| `raphael_s2_clip_b64` | Season 2 clip featuring Raphael | 1 segment (`00:00:00-00:02:15`) |
| `ep2_url_b64` | Episode 2 of the English dub | 1 segment (`00:01:30-00:08:30`) |
| `s1_full_url_b64` | Full Season 1 episode | 5 segments spread across the episode |

URLs are stored as base64-encoded strings in the playbook variables and decoded at deploy time via `base64 -d`.

### `harvest_dataset.py` — The Batch Harvester & Slicer

This Python script is the workhorse. It performs three jobs in sequence:

1. **Parse sources** — Reads `sources.txt`, skipping comment lines (`#`) and blank lines, splitting each entry on the `|` delimiter into a URL and a list of time ranges.
2. **Download raw audio** — For each URL/range pair not yet recorded in the done log, it downloads the specified segment and stores the raw audio file in `/opt/raphael-tts/dataset/raw/`.
3. **Slice into WAVs** — Uses `ffmpeg` silence detection to cut the raw audio into individual speech clips, writing sequentially numbered files (`raphael_001.wav`, `raphael_002.wav`, …) into `/opt/raphael-tts/dataset/wavs/`. The `next_clip_index()` function scans existing WAV files to determine the next available index, ensuring no naming collisions on incremental runs.

The script accepts command-line arguments via `argparse` and uses `subprocess` to shell out to `ffmpeg` for the actual audio processing.

### `.sliced_raw.log` — The Incremental Guard

This hidden log file records which raw segments have already been downloaded and sliced. On subsequent runs, the script checks this log and skips any segment already processed, making the pipeline **idempotent and incremental**—you can re-run it after adding new sources without re-downloading everything.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
deploy_raphael_harvester.yml
```

| Step | Ansible Task | What It Does |
|---|---|---|
| 1 | **Create dataset staging directories** | Creates `/opt/raphael-tts/dataset/`, `raw/`, and `wavs/` with a loop over the three paths |
| 2 | **Populate sources.txt** | Decodes the four base64 URL variables, writes them into `sources.txt` with their time ranges using a heredoc, then `chown`s the file |
| 3 | **Deploy harvester script** | Copies the inline Python script to `/opt/raphael-tts/scripts/harvest_dataset.py` with `0755` permissions |

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `pi4-worker-01` | Target host for the playbook |
| `raphael_user` | `maynard` (from `ansible_user`) | File ownership |
| `raphael_dir` | `/opt/raphael-tts` | Root install directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset staging root |

### Data Flow Summary

```
YouTube URLs (base64 in playbook vars)
        │
        ▼  (base64 -d at deploy time)
  sources.txt  ──────────────────────────────┐
        │                                    │
        ▼  (harvest_dataset.py reads it)    │
  Download raw audio ──► /dataset/raw/       │
        │                                    │
        ▼  (ffmpeg silence detection)       │
  Slice into clips ──► /dataset/wavs/        │
        │              raphael_001.wav ...   │
        ▼                                    │
  .sliced_raw.log (marks done) ◄────────────┘
```

### Operational Notes

- **No systemd unit or network port** — This is a batch job, not a persistent service. It is invoked manually or via cron on the worker node.
- **No manual setup required** — Running the playbook from the control node (`homelab-iac`) is sufficient to create directories, populate sources, and deploy the script.
- **Idempotent** — Re-running the playbook overwrites the script and sources file but does not delete existing WAVs or the done log, so previously harvested data is preserved.
- **Dependencies** — The worker node needs `ffmpeg` available on `PATH` for the slicing step, and whatever download tool the script invokes (via `subprocess`) for the raw audio fetch.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:49 PM EST.*
