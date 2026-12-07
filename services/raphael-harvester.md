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

This Python script is the engine of the pipeline. It performs three stages:

1. **Parse sources** — Reads `sources.txt`, skipping comments and blank lines, splitting each line on `|` to extract the URL and its list of time ranges.
2. **Download raw audio** — For each URL/range pair not yet recorded in the done log, it downloads the specified segment (via `yt-dlp` or similar, invoked through `subprocess`) and stores the result in `/opt/raphael-tts/dataset/raw/`.
3. **Slice into WAV clips** — Uses `ffmpeg` silence detection to cut each raw segment into individual speech clips, writing sequentially numbered files (`raphael_001.wav`, `raphael_002.wav`, …) into `/opt/raphael-tts/dataset/wavs/`. The `next_clip_index()` function scans existing WAV files to determine the next available index, ensuring no naming collisions across incremental runs.

The script accepts `argparse` arguments, allowing selective execution (e.g., download-only, slice-only, or full pipeline).

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

| Step | Task Name | What It Does |
|---|---|---|
| 1 | **Create dataset staging directories** | Creates `/opt/raphael-tts/dataset/`, `raw/`, and `wavs/` with correct ownership and `0755` permissions |
| 2 | **Populate sources.txt** | Decodes base64 URLs, writes the manifest file with all four source entries and their time ranges, then sets ownership |
| 3 | **Deploy harvester script** | Copies the inline Python script to `/opt/raphael-tts/scripts/harvest_dataset.py` with `0755` (executable) |

The playbook targets `pi4-worker-01` by default (overridable via `target_worker` variable) and runs with `become: true` (root privileges) to create directories under `/opt/`.

### Data Flow Diagram

```
sources.txt ──► harvest_dataset.py ──► raw/ ──► ffmpeg silence-slice ──► wavs/
     │                    │                                                │
  (URLs +          (downloads segments,                          (raphael_001.wav,
  time ranges)      appends to .sliced_raw.log)                   raphael_002.wav, …)
```

### Key Design Decisions

- **Incremental processing**: The `.sliced_raw.log` file acts as a checkpoint. On re-runs, the script skips segments already processed, making the pipeline idempotent and safe to re-execute after adding new sources.
- **Base64 URL encoding**: YouTube URLs are stored base64-encoded in the playbook to avoid shell-escaping issues with query parameters (`?v=…`) during Ansible template rendering.
- **Sequential clip naming**: WAV files use a zero-padded index (`raphael_NNN.wav`) derived from scanning existing files, ensuring deterministic ordering for downstream TTS training scripts.
- **No systemd unit or scheduled timer**: The harvester is run manually or on-demand rather than as a persistent service. It is a batch job, not a daemon.

### Relationship to Other Raphael Components

The harvester produces the raw training data that feeds into the **Raphael Piper TTS** voice model. It is distinct from `raphael-mapper` (a FastAPI AST/Web Contract microservice on `orin-nano` port `8003`), which handles code analysis rather than audio processing. The harvester runs exclusively on `pi4-worker-01` and has no network-facing ports or systemd integration—it is purely a filesystem-based batch pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:12 AM EST.*
