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

This Python script is the workhorse. It operates in two phases:

1. **Parse & Plan:** It reads `sources.txt`, extracts each URL and its time ranges, and checks the `.sliced_raw.log` to determine which segments have already been processed. This makes the script **incremental**—re-running it only harvests new or unprocessed segments.

2. **Download & Slice:** For each unprocessed segment, it downloads the relevant portion of the YouTube video into the `raw/` directory, then uses **ffmpeg** (invoked via `subprocess`) to perform silence-based slicing. The output is a series of individually numbered WAV files (`raphael_001.wav`, `raphael_002.wav`, etc.) written to the `wavs/` directory. The `next_clip_index()` function scans existing WAV files to determine the next sequential number, ensuring no naming collisions across runs.

The script accepts command-line arguments via `argparse`, allowing flexible invocation (e.g., dry runs, specific source filtering).

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is deployed via a single Ansible playbook:

```
deploy_raphael_harvester.yml
```

**Target host:** `pi4-worker-01` (overridable via the `target_worker` variable). The playbook runs with `become: true` (root privileges) to create directories under `/opt/`.

**Task sequence:**

| Step | Task | What Happens |
|---|---|---|
| 1 | Create dataset staging directories | Creates `dataset/`, `dataset/raw/`, and `dataset/wavs/` with correct ownership |
| 2 | Populate `sources.txt` | Decodes base64 URLs, writes the manifest with all URL-to-timerange mappings |
| 3 | Deploy `harvest_dataset.py` | Copies the Python script to `/opt/raphael-tts/scripts/` with executable permissions |

### Data Flow

```
sources.txt  ──►  harvest_dataset.py  ──►  raw/  ──►  ffmpeg silence-slice  ──►  wavs/
     │                   │                                                          │
     │            .sliced_raw.log ◄── marks segments as done                       │
     │                                                                             ▼
     └──────────────────────────────────────────────────────►  Piper TTS Training
```

1. The harvester reads `sources.txt` for URLs and time ranges.
2. It downloads raw audio segments into `raw/`.
3. ffmpeg slices each segment at silence boundaries, producing individual WAV files in `wavs/`.
4. Processed segments are logged in `.sliced_raw.log` to prevent re-processing.
5. The final WAV clips in `wavs/` are consumed downstream by the **Piper TTS** training pipeline (the parent project at `/opt/raphael-tts/`).

### Key Design Decisions

- **Incremental by design:** The `.sliced_raw.log` and `next_clip_index()` function ensure the script can be run repeatedly without duplicating work or overwriting existing clips.
- **Base64-encoded URLs:** Source URLs are base64-encoded in the playbook variables, keeping them out of plain text in the YAML and avoiding potential parsing issues with special characters.
- **No systemd unit:** Unlike `raphael-mapper` (which runs as a persistent FastAPI service on `orin-nano`), the harvester is a **batch script**—it is invoked manually or via cron, not as a long-running daemon.
- **Single worker target:** The service runs exclusively on `pi4-worker-01`, the Alpine-based Raspberry Pi 4 worker node, keeping the heavy download and ffmpeg processing off the main control plane.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:50 UTC.*
