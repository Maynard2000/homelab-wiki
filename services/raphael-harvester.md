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

All files and directories are owned by `raphael_user` (defaults to `maynard`, the Ansible user) with `0755` permissions.

---

## 2. What Each Component Does in Plain English

### `sources.txt` — The Source Manifest

This is a simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to pull. The playbook populates it with four base64-encoded URLs (decoded at deploy time) covering segments from the English dub of *The Great Sage / Raphael* series:

- **EP1** — five short segments (dialogue clips)
- **S2 Clip** — one continuous clip (00:00:00–00:02:15)
- **EP2** — one segment (00:01:30–00:08:30)
- **S1 Full** — five segments spread across a longer episode

### `harvest_dataset.py` — The Batch Pipeline

A self-contained Python 3 script that runs the full harvest cycle:

1. **Parse sources** — reads `sources.txt`, skipping comments and blank lines, splitting each line on `|` into a URL and a list of time ranges.
2. **Download** — uses `yt-dlp` (via `subprocess`) to pull the specified time range from each YouTube URL into `/opt/raphael-tts/dataset/raw/`.
3. **Slice** — applies `ffmpeg` silence detection to chop each raw file into individual utterance-level WAV clips, written to `/opt/raphael-tts/dataset/wavs/` with sequential names like `raphael_001.wav`, `raphael_002.wav`, etc.
4. **Incremental tracking** — maintains `.sliced_raw.log` so re-runs skip already-processed segments. The `next_clip_index()` function scans existing WAV files to determine the next sequential number, ensuring no naming collisions.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

**Target host:** `pi4-worker-01` (configurable via `target_worker` variable).

**Key playbook tasks in order:**

1. **Create directories** — `ansible.builtin.file` loop creates `dataset/`, `dataset/raw/`, and `dataset/wavs/` with correct ownership and `0755` mode.
2. **Populate `sources.txt`** — decodes four base64-encoded YouTube URLs at runtime, writes the manifest via a heredoc, and sets ownership.
3. **Deploy `harvest_dataset.py`** — uses `ansible.builtin.copy` to write the full Python script inline to `/opt/raphael-tts/scripts/`, executable mode `0755`.

### Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `pi4-worker-01` | Ansible host to deploy on |
| `raphael_user` | `maynard` | File ownership user |
| `raphael_dir` | `/opt/raphael-tts` | Root install prefix |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset staging root |

### Data Flow

```
YouTube URLs (base64 in playbook vars)
        │
        ▼
  sources.txt ──► harvest_dataset.py
                        │
              ┌─────────┴─────────┐
              ▼                   ▼
         raw/ (downloads)    wavs/ (sliced clips)
              │                   │
              └── .sliced_raw.log ◄── (incremental guard)
```

### No Systemd Unit or Network Exposure

This service is **not** a long-running daemon. It has no systemd unit, no listening ports, and no reverse-proxy integration. It is invoked manually (or via cron) on the worker node after deployment. The output WAV files in `/opt/raphael-tts/dataset/wavs/` are consumed downstream by the Piper TTS training pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:56 AM EST.*
