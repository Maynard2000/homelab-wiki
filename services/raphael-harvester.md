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
2. **Download raw audio** — For each URL/range pair not yet recorded in the done log, it downloads the specified segment from YouTube into `/opt/raphael-tts/dataset/raw/`.
3. **Slice into WAV clips** — Uses `ffmpeg` silence detection to chop each raw segment into individual utterance-sized WAV files, writing them to `/opt/raphael-tts/dataset/wavs/` with sequential names like `raphael_001.wav`, `raphael_002.wav`, etc.

The script uses `argparse` for CLI arguments, `subprocess` to shell out to `ffmpeg`, and `pathlib` for filesystem operations. It is fully **incremental**: the `.sliced_raw.log` file records which raw segments have already been processed, so re-running the script only picks up new or unprocessed entries.

### `.sliced_raw.log` — The Incremental Checkpoint

A simple log file that acts as a bookmark. Each time a raw segment is successfully sliced, it is appended here. On the next run, the script checks this log and skips anything already listed, making the pipeline safe to re-run without duplicating work.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
deploy_raphael_harvester.yml
```

| Playbook Task | What It Does |
|---|---|
| **Create dataset staging directories** | Uses `ansible.builtin.file` with a loop to create `/opt/raphael-tts/dataset/`, `raw/`, and `wavs/` with `0755` permissions owned by `raphael_user`. |
| **Populate sources.txt** | Decodes each base64 URL variable via `base64 -d`, then writes a heredoc to `sources.txt` with the four URL-to-timerange mappings. Some URLs have trailing `=` padding stripped via `sed 's/=$//'`. |
| **Deploy harvester script** | Uses `ansible.builtin.copy` to write `harvest_dataset.py` inline (content embedded in the playbook) to `/opt/raphael-tts/scripts/`, with `0755` executable permissions. |

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `pi4-worker-01` | Target host for deployment |
| `raphael_user` | `maynard` (from `ansible_user`) | File ownership |
| `raphael_dir` | `/opt/raphael-tts` | Root install directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset root |

### Data Flow

```
YouTube URLs (base64-encoded in playbook vars)
        │
        ▼  base64 -d
  sources.txt  ──►  harvest_dataset.py
        │                    │
        │                    ▼
        │              Download raw audio
        │                    │
        │                    ▼
        │              /dataset/raw/
        │                    │
        │                    ▼  ffmpeg silence detection
        │              /dataset/wavs/
        │              raphael_001.wav, raphael_002.wav, ...
        │                    │
        │                    ▼
        └──────────►  .sliced_raw.log (incremental tracking)
```

### Naming Convention

The harvester auto-increments clip indices by scanning existing `raphael_*.wav` files in the output directory, extracting the highest numeric suffix, and continuing from there. This ensures no filename collisions across multiple runs.

### No systemd Unit or Network Port

Unlike other Raphael services (e.g., `raphael-mapper` on `orin-nano:8003`), the harvester is **not** a long-running service. It is a **batch script** invoked manually or via cron. There is no systemd unit, no listening port, and no persistent process—it runs to completion and exits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:31 UTC.*
