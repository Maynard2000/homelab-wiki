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

This Python 3 script is the engine of the pipeline. It performs three jobs in sequence:

1. **Parse sources** — Reads `sources.txt`, skipping comment lines (`#`) and blank lines, splitting each entry on the `|` delimiter to extract the URL and its list of time ranges.
2. **Download & slice** — For each time range, it downloads the relevant audio segment (via `yt-dlp` or similar, invoked through `subprocess`) into the `raw/` directory, then uses `ffmpeg` silence detection to chop the raw audio into individual WAV clips. Each clip is written to `wavs/` with a sequential name like `raphael_001.wav`, `raphael_002.wav`, etc.
3. **Incremental tracking** — After processing a segment, it records the entry in `.sliced_raw.log`. On subsequent runs, already-processed segments are skipped, making the pipeline idempotent and safe to re-run.

The script uses `argparse` for CLI arguments, `re` for extracting clip indices from existing filenames (so numbering continues correctly across runs), and `subprocess` to shell out to external tools.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
deploy_raphael_harvester.yml
```

**Target host:** `pi4-worker-01` (configurable via `target_worker` variable). The playbook runs with `become: true` (root privileges).

**Task sequence:**

| # | Task | What It Does |
|---|---|---|
| 1 | **Create dataset staging directories** | Uses `ansible.builtin.file` in a loop to create `/opt/raphael-tts/dataset/`, `raw/`, and `wavs/` with correct ownership and `0755` permissions. |
| 2 | **Populate `sources.txt`** | Decodes each base64 URL variable via `base64 -d` (with `sed 's/=$//'` to strip trailing padding), then writes a heredoc-formatted `sources.txt` with all four URL-to-timerange mappings. Sets ownership to `raphael_user`. |
| 3 | **Deploy `harvest_dataset.py`** | Uses `ansible.builtin.copy` to write the full Python script inline to `/opt/raphael-tts/scripts/harvest_dataset.py` with `0755` permissions. Jinja2 variables (`{{ dataset_dir }}`) are resolved at playbook runtime, so the script's path constants are baked in at deploy time. |

### Data Flow

```
sources.txt
    │
    ▼
harvest_dataset.py
    │
    ├──► raw/          (downloaded audio segments)
    │
    ├──► wavs/         (silence-sliced WAV clips: raphael_001.wav, ...)
    │
    └──► .sliced_raw.log  (incremental progress tracker)
```

### Key Design Decisions

- **No systemd unit or cron job** — The harvester is a manual/batch tool, not a persistent service. It is invoked on demand by the operator.
- **Base64-encoded URLs** — Keeps the playbook self-contained and avoids storing raw URLs in plaintext in version control.
- **Inline script deployment** — The Python script is embedded directly in the playbook via `ansible.builtin.copy` with `content:`, eliminating the need for a separate file in the repo.
- **Incremental by design** — The `.sliced_raw.log` and the `next_clip_index()` function ensure that re-running the harvester never duplicates work or overwrites existing clips.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:26 UTC.*
