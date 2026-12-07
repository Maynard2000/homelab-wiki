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

This Python script is the engine of the pipeline. It performs three phases:

1. **Parse** — Reads `sources.txt`, splitting each line on `|` to extract the URL and its comma-separated time ranges. Comment lines (starting with `#`) and blank lines are skipped.
2. **Download** — For each source, it invokes `yt-dlp` (via `subprocess`) to pull the specified time segment from YouTube and save it as a raw audio file into `/opt/raphael-tts/dataset/raw/`.
3. **Slice** — Uses `ffmpeg`'s silence detection to chop each raw file into individual WAV clips, writing them sequentially into `/opt/raphael-tts/dataset/wavs/` with filenames following the pattern `raphael_NNN.wav`.

The script maintains a **done log** (`.sliced_raw.log`) so that re-running it skips segments that have already been processed—making the pipeline safely incremental.

The `next_clip_index()` function scans the `wavs/` directory for existing `raphael_*.wav` files, extracts the highest numeric suffix via regex, and returns the next available index. This guarantees no filename collisions across runs.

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
| 1 | **Create dataset staging directories** | Uses `ansible.builtin.file` in a loop to create `dataset/`, `dataset/raw/`, and `dataset/wavs/` with `0755` permissions owned by `raphael_user`. |
| 2 | **Populate `sources.txt`** | Decodes each base64 URL variable via shell (`base64 -d`), then writes a heredoc into `sources.txt` with the format `URL \| time-ranges`. Ownership is set with `chown`. |
| 3 | **Deploy `harvest_dataset.py`** | Uses `ansible.builtin.copy` to write the Python script inline (content embedded in the playbook) to `/opt/raphael-tts/scripts/harvest_dataset.py` with `0755` mode. |

### Data Flow Diagram

```
sources.txt ──parse──▶ harvest_dataset.py
                            │
                            ├── yt-dlp ──▶ /opt/raphael-tts/dataset/raw/
                            │
                            └── ffmpeg (silence detect) ──▶ /opt/raphael-tts/dataset/wavs/
                                                              raphael_001.wav
                                                              raphael_002.wav
                                                              ...
```

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `pi4-worker-01` | Ansible inventory host to deploy to |
| `raphael_user` | `maynard` (from `ansible_user`) | File ownership on the worker |
| `raphael_dir` | `/opt/raphael-tts` | Root install prefix |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset root (hardcoded into the script at deploy time) |

### Operational Notes

- **No systemd unit or cron job** is defined in this playbook—the harvester is run manually or on-demand by the operator after deployment.
- **No network ports** are opened; this is a purely batch/CLI tool.
- The script uses `argparse`, suggesting it accepts command-line flags (e.g., to filter sources or override paths), though the full argument definitions are beyond the truncated playbook content.
- All external tool dependencies (`yt-dlp`, `ffmpeg`) must already be installed on `pi4-worker-01`—the playbook does not install them, implying they are managed by a separate base-provisioning playbook or pre-installed on the Alpine image.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:59 AM EST.*
