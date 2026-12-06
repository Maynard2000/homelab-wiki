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

This Python script is the engine of the pipeline. It performs three jobs in sequence:

1. **Parse sources** — Reads `sources.txt`, skipping comments and blank lines, and splits each line on `|` to extract the URL and its list of time ranges.
2. **Download & slice** — For each URL/range pair, it downloads the relevant audio segment and uses `ffmpeg` silence detection to cut the raw audio into individual WAV clips. Each clip is named sequentially (`raphael_001.wav`, `raphael_002.wav`, …) by scanning the `wavs/` directory for the highest existing index.
3. **Track progress** — After processing a raw segment, it appends an entry to `.sliced_raw.log`. On subsequent runs, the script checks this log and skips any segment already processed, making the pipeline **incremental**—you can re-run it safely after adding new sources without re-downloading everything.

The script uses only Python standard library modules (`argparse`, `re`, `subprocess`, `pathlib`) plus `ffmpeg` as an external dependency.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

| Playbook Task | What It Does |
|---|---|
| **Create dataset staging directories** | Uses `ansible.builtin.file` in a loop to create `/opt/raphael-tts/dataset/`, `raw/`, and `wavs/` with correct ownership and `0755` permissions. |
| **Populate sources.txt** | Decodes the four base64 URL variables via `base64 -d` (with `sed 's/=$//'` to strip trailing padding), then writes a heredoc into `sources.txt` with the decoded URLs and their hardcoded time ranges. Sets ownership afterward. |
| **Deploy harvest_dataset.py** | Uses `ansible.builtin.copy` to write the full Python script inline into `/opt/raphael-tts/scripts/harvest_dataset.py` with `0755` permissions. Jinja2 variables (`{{ dataset_dir }}`) are resolved at deploy time and baked into the script's path constants. |

### Data Flow

```
sources.txt
    │
    ▼
harvest_dataset.py
    │
    ├──► Downloads raw audio segments ──► /opt/raphael-tts/dataset/raw/
    │
    ├──► ffmpeg silence-detection slicing
    │
    ├──► Writes numbered WAV clips ──► /opt/raphael-tts/dataset/wavs/
    │         (raphael_001.wav, raphael_002.wav, …)
    │
    └──► Appends to .sliced_raw.log (incremental tracking)
```

### Key Design Decisions

- **No systemd unit or cron job** — The harvester is a manual/on-demand batch script, not a persistent service. You invoke it by SSHing into `pi4-worker-01` and running `python3 /opt/raphael-tts/scripts/harvest_dataset.py`.
- **Base64-encoded URLs** — YouTube URLs are stored as base64 strings in the playbook to avoid special characters (`?`, `=`) interfering with YAML parsing.
- **Incremental by design** — The `.sliced_raw.log` file ensures idempotent re-runs. Adding new lines to `sources.txt` and re-running the script will only process the new segments.
- **Sequential clip naming** — The `next_clip_index()` function globs `wavs/raphael_*.wav`, extracts the highest numeric suffix via regex, and increments from there, guaranteeing no naming collisions across runs.
- **Host targeting** — The playbook defaults to `pi4-worker-01` but accepts a `target_worker` variable override, allowing deployment to any Alpine worker node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:39 UTC.*
