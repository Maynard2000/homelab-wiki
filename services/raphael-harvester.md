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

1. **Parse sources** — Reads `sources.txt`, skipping comments and blank lines, splitting each line on the `|` delimiter to extract the URL and its list of time ranges.
2. **Download & slice** — For each time range, it downloads the relevant audio segment and uses `ffmpeg` silence detection to cut it into individual WAV clips. Each clip is named sequentially (`raphael_001.wav`, `raphael_002.wav`, …) by scanning the `wavs/` directory for the highest existing index.
3. **Track progress** — After processing a raw segment, it appends an entry to `.sliced_raw.log`. On subsequent runs, any segment already logged is skipped, making the pipeline **incremental**—you can re-run it safely without duplicating work.

The script uses only Python standard library modules (`argparse`, `re`, `subprocess`, `pathlib`) plus `ffmpeg` as an external dependency.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Flow

The playbook `deploy_raphael_harvester.yml` targets `pi4-worker-01` (configurable via the `target_worker` variable) and runs with `become: true` (root privileges). It executes three tasks in order:

| # | Task | Module | What It Does |
|---|---|---|---|
| 1 | **Create dataset staging directories** | `ansible.builtin.file` | Creates `/opt/raphael-tts/dataset/`, `raw/`, and `wavs/` with a loop, setting ownership to `raphael_user` and mode `0755`. |
| 2 | **Populate `sources.txt`** | `ansible.builtin.shell` | Decodes each base64 URL variable, strips trailing padding with `sed 's/=$//'`, then writes a heredoc into `sources.txt` with all four source lines. Finally `chown`s the file to `raphael_user`. |
| 3 | **Deploy `harvest_dataset.py`** | `ansible.builtin.copy` | Writes the full Python script inline (via the `content:` parameter) to `/opt/raphael-tts/scripts/harvest_dataset.py`, setting mode `0755` so it is directly executable. |

### Data Flow Diagram

```
sources.txt ──► harvest_dataset.py ──► raw/ (intermediate audio)
                                            │
                                            ▼
                                      ffmpeg silence detect
                                            │
                                            ▼
                                      wavs/raphael_NNN.wav
                                            │
                                            ▼
                                   Piper TTS training pipeline
```

### Key Design Decisions

- **No systemd unit or cron job** — The harvester is a manual/batch tool. You invoke it by SSH-ing into the worker and running `python3 /opt/raphael-tts/scripts/harvest_dataset.py` (with optional `argparse` flags). It is not a long-running daemon.
- **Base64-encoded URLs** — Storing YouTube URLs as base64 in the playbook avoids shell-escaping issues with query parameters (`?v=...`) and keeps the manifest clean.
- **Incremental by design** — The `.sliced_raw.log` file acts as a checkpoint. This means you can add new entries to `sources.txt` and re-run the script; only new segments will be processed.
- **Sequential clip naming** — The `next_clip_index()` function globs `wavs/raphael_*.wav`, extracts the numeric suffix via regex, and returns the next available index. This guarantees no filename collisions across runs.
- **All-in-one playbook** — Everything (directories, manifest, script) is deployed in a single Ansible run. There are no external dependencies beyond `ffmpeg` being available on the Alpine worker.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:26 AM EST.*
