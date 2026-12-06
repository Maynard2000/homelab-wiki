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

1. **Parse sources** — Reads `sources.txt`, skipping comments and blank lines, splitting each line on `|` to extract the URL and its list of time ranges.
2. **Download & slice** — For each time range, it downloads the relevant audio segment (via `subprocess` calls to external tools like `yt-dlp` and `ffmpeg`), then applies silence detection to cut the raw audio into individual WAV clips. Each clip is named sequentially as `raphael_N.wav` (e.g., `raphael_1.wav`, `raphael_2.wav`).
3. **Incremental tracking** — The script checks `.sliced_raw.log` to determine which raw segments have already been processed, so re-running the harvester only picks up new or unprocessed entries. The `next_clip_index()` function scans the `wavs/` directory for the highest existing `raphael_N.wav` number and continues from there, preventing filename collisions.

The script uses `argparse` for CLI arguments, `re` for regex-based filename parsing, and `subprocess` for shelling out to download/slicing tools.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

**Target host:** `pi4-worker-01` (configurable via the `target_worker` variable). The playbook runs with `become: true` (root privileges) to create directories under `/opt/`.

### Task Sequence

| # | Task | What It Does |
|---|---|---|
| 1 | **Create dataset staging directories** | Uses `ansible.builtin.file` in a loop to create `/opt/raphael-tts/dataset/`, `raw/`, and `wavs/` with `0755` permissions owned by `raphael_user`. |
| 2 | **Populate `sources.txt`** | Decodes each base64 URL variable, strips trailing `=` padding via `sed`, then writes a heredoc-formatted `sources.txt` with one `URL \| ranges` line per source. Sets ownership to `raphael_user`. |
| 3 | **Deploy `harvest_dataset.py`** | Uses `ansible.builtin.copy` to write the Python script to `/opt/raphael-tts/scripts/harvest_dataset.py` with `0755` mode. Jinja2 variables (`dataset_dir`) are interpolated at deploy time, so the script's path constants are baked in. |

### Data Flow Diagram

```
sources.txt ──► harvest_dataset.py ──► raw/ (downloaded audio segments)
                                              │
                                              ▼
                                     ffmpeg silence detection
                                              │
                                              ▼
                                     wavs/raphael_N.wav  ──► Piper TTS training
                                              │
                                              ▼
                                     .sliced_raw.log (incremental state)
```

### Key Design Decisions

- **No systemd unit or cron job** is defined in the playbook—the harvester is run manually or on-demand by the operator. It is a batch tool, not a persistent service.
- **No network ports** are opened; the script communicates outbound to YouTube only.
- **Base64 encoding** of URLs in playbook variables keeps them out of plain-text logs and version-control diffs, a lightweight obfuscation measure.
- **Incremental design** via `.sliced_raw.log` and sequential clip numbering means the pipeline is safe to re-run without duplicating work or overwriting existing clips.
- **All paths are Jinja2-interpolated** at deploy time from the `dataset_dir` variable, making the script relocatable by simply changing the variable and re-running the playbook.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:28 UTC.*
