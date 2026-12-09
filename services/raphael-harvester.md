# Raphael Harvester Service

## Overview

The **Raphael Harvester Service** is a batch data-collection pipeline deployed on the homelab's Alpine worker node. Its job is to download specific segments from YouTube videos, slice them into individual WAV clips using silence detection, and stage them as a training dataset for the Raphael Piper TTS voice model. It is entirely provisioned and managed through an Ansible playbook—no manual setup is required on the worker.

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

All files and directories are owned by `raphael_user` (defaults to `maynard`, the Ansible user) with `0755` permissions.

---

## 2. What Each Component Does in Plain English

### `sources.txt` — The Source Manifest

This is a simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to pull. The URLs are stored base64-encoded in the playbook variables and decoded at deploy time. Four source videos are configured:

- **EP1** — multiple short segments across the episode
- **S2 Clip** — a single ~2-minute segment
- **EP2** — one ~7-minute segment
- **S1 Full** — five segments spread across a long-form video

### `harvest_dataset.py` — The Harvester & Slicer

A self-contained Python 3 script with no external dependencies beyond `subprocess` calls to `yt-dlp` and `ffmpeg`. Its workflow:

1. **Parse sources** — reads `sources.txt`, splits each line on `|` to extract the URL and time ranges.
2. **Check done log** — skips any segment already recorded in `.sliced_raw.log` so re-runs are incremental.
3. **Download** — invokes `yt-dlp` to fetch the specified time range from YouTube, saving raw audio into `/opt/raphael-tts/dataset/raw/`.
4. **Slice** — runs `ffmpeg` with silence detection to cut the raw audio into individual WAV clips, written to `/opt/raphael-tts/dataset/wavs/` with sequential names like `raphael_001.wav`, `raphael_002.wav`, etc.
5. **Log** — appends each completed segment to `.sliced_raw.log` so future runs skip it.

The `next_clip_index()` function scans existing WAV files to determine the next sequential number, ensuring no naming collisions across runs.

---

## 3. How It Is Deployed & Wired Together

### Deployment Target

The playbook targets the Alpine worker node via the `target_worker` variable, defaulting to `pi4-worker-01`. It runs with `become: true` (root privileges) to create directories under `/opt/`.

### Playbook Task Flow

The `deploy_raphael_harvester.yml` playbook executes four tasks in sequence:

1. **Create directories** — uses `ansible.builtin.file` in a loop to create `dataset/`, `dataset/raw/`, and `dataset/wavs/` with correct ownership and `0755` mode.
2. **Populate `sources.txt`** — decodes the four base64-encoded YouTube URLs from playbook variables, then writes them into `sources.txt` via a heredoc. Each URL is paired with its specific time ranges. Ownership is set to `raphael_user`.
3. **Deploy the harvester script** — uses `ansible.builtin.copy` to write `harvest_dataset.py` to `/opt/raphael-tts/scripts/` with `0755` permissions. The script content is embedded directly in the playbook (no external file dependency).

### Data Flow Summary

```
sources.txt  ──►  harvest_dataset.py  ──►  yt-dlp (download)
                                                │
                                                ▼
                                         dataset/raw/  ──►  ffmpeg (silence slice)
                                                                │
                                                                ▼
                                                         dataset/wavs/
                                                         raphael_NNN.wav
```

### Key Variables

| Variable | Default Value |
|---|---|
| `target_worker` | `pi4-worker-01` |
| `raphael_user` | `maynard` (from `ansible_user`) |
| `raphael_dir` | `/opt/raphael-tts` |
| `dataset_dir` | `/opt/raphael-tts/dataset` |

### Operational Notes

- **Incremental by design**: The `.sliced_raw.log` file ensures that re-running the playbook or the script manually will only process new segments.
- **No systemd unit**: The harvester is not configured as a persistent service. It is run on-demand (manually or via cron) after deployment.
- **No network exposure**: The service operates entirely on the worker node's filesystem with no open ports or API endpoints.
- **Dependencies**: Requires `yt-dlp` and `ffmpeg` to be available on the worker node's `PATH`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:43 AM EST.*
