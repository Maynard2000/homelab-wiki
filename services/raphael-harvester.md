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

1. **Parse sources** — Reads `sources.txt`, skipping comments and blank lines, splitting each line on `|` to extract the URL and its list of time ranges.
2. **Download & slice** — For each time range, it downloads the relevant segment from YouTube (via `yt-dlp` or similar, invoked through `subprocess`), then uses `ffmpeg` silence detection to chop the raw audio into individual speech clips.
3. **Incremental tracking** — It maintains a done log (`.sliced_raw.log`) so that re-running the script skips already-processed segments. Output clips are named sequentially (`raphael_001.wav`, `raphael_002.wav`, …) by scanning the `wavs/` directory for the highest existing index.

The script uses `argparse` for CLI options, `re` for filename index extraction, and `subprocess` to shell out to external tools.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
deploy_raphael_harvester.yml
```

| Playbook Task | What It Does |
|---|---|
| **Create dataset staging directories** | Uses `ansible.builtin.file` in a loop to create `/opt/raphael-tts/dataset/`, `raw/`, and `wavs/` with correct ownership and `0755` mode. |
| **Populate sources.txt** | Decodes each base64 URL variable via shell (`base64 -d`), then writes a heredoc into `sources.txt` with the decoded URLs and their time ranges. Sets ownership afterward. |
| **Deploy harvester script** | Uses `ansible.builtin.copy` to write `harvest_dataset.py` inline into `/opt/raphael-tts/scripts/`, with Jinja2 variables (`dataset_dir`) resolved at deploy time. Sets mode `0755`. |

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `pi4-worker-01` | Ansible host targeting the Alpine worker |
| `raphael_user` | `maynard` (from `ansible_user`) | File ownership for all deployed artifacts |
| `raphael_dir` | `/opt/raphael-tts` | Root install directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset root (also baked into the Python script) |

### Data Flow

```
sources.txt ──► harvest_dataset.py ──► raw/ (downloaded segments)
                                            │
                                            ▼
                                     ffmpeg silence detection
                                            │
                                            ▼
                                     wavs/raphael_NNN.wav
                                            │
                                            ▼
                                   Piper TTS training pipeline
```

The playbook runs with `become: true` (root privileges) to create directories under `/opt/`. The script itself runs as `raphael_user` and is invoked manually or via cron—it is **not** registered as a systemd service. It is a batch tool, not a daemon.

### Relationship to Other Raphael Components

The harvester feeds the **Piper TTS voice model** training pipeline. It is distinct from `raphael-mapper` (a FastAPI AST/Web Contract microservice on `orin-nano`, port `8003`, managed by `raphael-mapper.service`), which serves a completely different purpose—code inspection for the Scout & Surgeon editing pipeline. The harvester has no network-facing port and no systemd unit; it is purely a filesystem-based batch process on `pi4-worker-01`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:19 AM EST.*
