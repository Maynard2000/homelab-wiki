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
2. **Download & slice** — For each time range, it downloads the relevant audio segment and uses `ffmpeg` silence detection to cut it into individual WAV clips. Each clip is named sequentially (`raphael_001.wav`, `raphael_002.wav`, …) by scanning the `wavs/` directory for the highest existing index.
3. **Track progress** — After processing a raw segment, it appends an entry to `.sliced_raw.log`. On subsequent runs, any segment already listed in the done log is skipped, making the pipeline **incremental**—you can re-run it safely without re-downloading or re-slicing completed work.

The script uses only Python stdlib modules (`argparse`, `re`, `subprocess`, `pathlib`) plus `ffmpeg` as an external dependency.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

**Target host:** `pi4-worker-01` (configurable via the `target_worker` variable). The playbook runs with `become: true` (root privileges) to create directories under `/opt/`.

### Task-by-Task Breakdown

| # | Ansible Task | What It Does |
|---|---|---|
| 1 | **Create dataset staging directories** | Uses `ansible.builtin.file` in a loop to create `dataset/`, `dataset/raw/`, and `dataset/wavs/` with `0755` permissions owned by `raphael_user`. |
| 2 | **Populate `sources.txt`** | Decodes each base64 URL variable via `base64 -d` (with `sed 's/=$//'` to strip trailing padding), then writes a heredoc to `sources.txt` containing all URL-to-timerange mappings. Ownership is set with `chown`. |
| 3 | **Deploy `harvest_dataset.py`** | Uses `ansible.builtin.copy` to write the full Python script inline into `/opt/raphael-tts/scripts/harvest_dataset.py` with `0755` permissions. |

### Data Flow Diagram

```
sources.txt ──► harvest_dataset.py ──► raw/ (intermediate audio)
                                            │
                                            ▼
                                    ffmpeg silence detection
                                            │
                                            ▼
                                    wavs/raphael_NNN.wav
                                            │
                                            ▼
                                    .sliced_raw.log (done tracking)
```

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `pi4-worker-01` | Ansible inventory host to deploy to |
| `raphael_user` | `maynard` (from `ansible_user`) | File ownership on the worker |
| `raphael_dir` | `/opt/raphael-tts` | Root install prefix |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset staging root |

### Operational Notes

- **No systemd unit** is defined for the harvester—it is a manually triggered batch job, not a persistent service. You run it by SSH-ing into the worker and executing `python3 /opt/raphael-tts/scripts/harvest_dataset.py`.
- **No network ports** are opened; the script makes outbound HTTPS requests to YouTube only.
- **Idempotent by design**: the `.sliced_raw.log` and the sequential clip naming ensure that repeated runs pick up where they left off without duplicating work.
- **Dependencies**: The worker needs `ffmpeg` installed (typically via `apk add ffmpeg` on Alpine) and `yt-dlp` or equivalent for audio extraction, invoked through `subprocess` calls in the script.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:59 UTC.*
