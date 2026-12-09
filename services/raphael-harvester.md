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

This is a simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to pull. The URLs are stored base64-encoded in the playbook variables and decoded at deploy time.

### `harvest_dataset.py` — The Batch Pipeline

A self-contained Python script that:

- **Parses** `sources.txt` into `(url, [ranges])` tuples.
- **Downloads** each segment from YouTube (via `yt-dlp` or similar subprocess call).
- **Slices** the downloaded audio into individual clips using ffmpeg silence detection.
- **Names** output clips sequentially as `raphael_001.wav`, `raphael_002.wav`, etc.
- **Tracks** completed work in `.sliced_raw.log` so re-runs are incremental—already-processed segments are skipped.

### Directory Layout

```
/opt/raphael-tts/
├── scripts/
│   └── harvest_dataset.py
└── dataset/
    ├── sources.txt
    ├── .sliced_raw.log
    ├── raw/          ← intermediate downloads
    └── wavs/         ← final TTS-ready clips
```

---

## 3. How It Is Deployed & Wired Together

### Deployment Target

The playbook targets the worker node via the `target_worker` variable, defaulting to `pi4-worker-01`. It runs with `become: true` (root privileges) to create directories under `/opt/`.

### Playbook Task Flow

1. **Create directories** — An `ansible.builtin.file` loop ensures `dataset/`, `dataset/raw/`, and `dataset/wavs/` exist with correct ownership and `0755` mode.
2. **Populate `sources.txt`** — A shell task decodes the four base64-encoded YouTube URLs (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`) and writes the manifest with their associated time ranges using a heredoc.
3. **Deploy the script** — An `ansible.builtin.copy` task writes `harvest_dataset.py` inline (no external file dependency), making the deployment fully self-contained.

### Data Flow

```
YouTube URLs + time ranges
        │
        ▼
  harvest_dataset.py
        │
        ├──▶ raw/ (downloaded segments)
        │
        ▼
  ffmpeg silence-slicer
        │
        ▼
  wavs/raphael_NNN.wav  ──▶  Piper TTS training
```

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `pi4-worker-01` | Ansible host to deploy on |
| `raphael_user` | `maynard` | File ownership user |
| `raphael_dir` | `/opt/raphael-tts` | Root install path |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset staging root |

### Incremental Design

The `.sliced_raw.log` file acts as a checkpoint. On each run, the script compares the log against `sources.txt` entries and only processes new or unprocessed segments. This makes the pipeline safe to re-run idempotently—useful when new source material is added to the manifest.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:50 AM EST.*
