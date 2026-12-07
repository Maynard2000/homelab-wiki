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

This Python 3 script is the core logic of the pipeline. It performs three jobs in sequence:

1. **Parse sources** — Reads `sources.txt`, skipping comment lines and blank lines, splitting each line on the `|` delimiter to extract a URL and its list of time ranges.
2. **Download & slice** — For each time range, it downloads the relevant audio segment (via `yt-dlp` or similar, invoked through `subprocess`), then uses `ffmpeg` silence detection to cut the raw audio into individual WAV clips. Each clip is named sequentially (`raphael_001.wav`, `raphael_002.wav`, …) by scanning the `wavs/` directory for the highest existing index.
3. **Track progress** — After processing a raw segment, it appends an entry to `.sliced_raw.log` so that subsequent runs skip already-completed work. This makes the pipeline **incremental**: you can re-run it safely after adding new sources without re-downloading or re-slicing existing clips.

The script uses `argparse` for CLI options and `pathlib.Path` for all filesystem operations, keeping paths consistent with the Ansible-provisioned directory layout.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

**Target host:** `pi4-worker-01` (configurable via the `target_worker` variable). The playbook runs with `become: true` (root privileges) to create directories under `/opt/`.

**Task sequence:**

| # | Task | What It Does |
|---|---|---|
| 1 | **Create dataset staging directories** | Uses `ansible.builtin.file` in a loop to create `dataset/`, `dataset/raw/`, and `dataset/wavs/` with `0755` permissions owned by `raphael_user`. |
| 2 | **Populate `sources.txt`** | Decodes each base64 URL variable via `base64 -d`, then writes a heredoc to `sources.txt` containing the decoded URLs paired with their time ranges. Runs `chown` to set ownership. |
| 3 | **Deploy `harvest_dataset.py`** | Uses `ansible.builtin.copy` to write the Python script inline (content embedded in the playbook) to `/opt/raphael-tts/scripts/harvest_dataset.py` with `0755` permissions. |

### Data Flow

```
sources.txt
    │
    ▼
harvest_dataset.py
    │
    ├──► Downloads raw audio segments ──► /opt/raphael-tts/dataset/raw/
    │
    ├──► ffmpeg silence-slices each segment
    │         │
    │         ▼
    │    /opt/raphael-tts/dataset/wavs/raphael_NNN.wav
    │
    └──► Appends to .sliced_raw.log (incremental tracking)
```

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `pi4-worker-01` | Ansible inventory host to deploy to |
| `raphael_user` | `maynard` (from `ansible_user`) | File ownership on the worker |
| `raphael_dir` | `/opt/raphael-tts` | Root install directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset staging root |

### No Systemd Unit or Network Port

Unlike other Raphael services (e.g., `raphael-mapper` on `orin-nano:8003`), the harvester is **not** a long-running daemon. It has no systemd unit, no listening port, and no network exposure. It is a **batch job**—invoked manually or via cron—on the Alpine worker node. The output WAV files in `/opt/raphael-tts/dataset/wavs/` are consumed downstream by the Piper TTS training pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:38 PM EST.*
