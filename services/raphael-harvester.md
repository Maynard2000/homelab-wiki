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
| **Done Log** | `/opt/raphael-tts/dataset/.sliced_raw.log` | Tracks which raw segments have already been processed |

All files and directories are owned by `raphael_user` (defaults to `maynard`, the Ansible user) with `0755` permissions.

---

## 2. What Each Component Does in Plain English

### `sources.txt` — The Source Manifest

This is a simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook populates it with four base64-encoded URLs pointing to English Dub segments (Episode 1, Season 2 clip, Episode 2, and Season 1 full), decoded at deploy time.

### `harvest_dataset.py` — The Batch Harvester & Slicer

A self-contained Python 3 script that:

- **Parses** `sources.txt` into a list of `(url, [ranges])` tuples.
- **Downloads** each time range from YouTube using `yt-dlp` (or equivalent) into the `raw/` directory.
- **Slices** each raw file into individual clips using `ffmpeg` silence detection, writing numbered `raphael_NNN.wav` files into `wavs/`.
- **Tracks progress** via `.sliced_raw.log` so re-runs skip already-processed segments (incremental operation).
- **Auto-indexes** clip numbers by scanning existing `raphael_*.wav` files and continuing from the highest index found.

### Directory Layout

```
/opt/raphael-tts/
├── scripts/
│   └── harvest_dataset.py
└── dataset/
    ├── sources.txt
    ├── .sliced_raw.log
    ├── raw/          ← intermediate downloads
    └── wavs/         ← final training clips
```

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

The entire service is provisioned via a single Ansible playbook:

- **Playbook**: `deploy_raphael_harvester.yml`
- **Target host**: `pi4-worker-01` (configurable via `target_worker` variable)
- **Privilege escalation**: `become: true` (runs as root to create `/opt` paths)

### Playbook Task Flow

1. **Create directories** — Ensures `dataset/`, `dataset/raw/`, and `dataset/wavs/` exist with correct ownership and `0755` permissions.
2. **Populate `sources.txt`** — Decodes four base64-encoded YouTube URLs, writes them with their time-range mappings into the manifest file, and sets ownership.
3. **Deploy `harvest_dataset.py`** — Copies the full Python script inline (via `ansible.builtin.copy` with `content:` block) to `/opt/raphael-tts/scripts/`, making it executable.

### Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `pi4-worker-01` | Ansible host to deploy on |
| `raphael_user` | `maynard` | File ownership user |
| `raphael_dir` | `/opt/raphael-tts` | Root install path |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset staging root |

### Data Flow

```
YouTube URLs + time ranges
        │
        ▼ (yt-dlp / ffmpeg download)
  dataset/raw/  ─── intermediate audio files
        │
        ▼ (ffmpeg silence-detect slice)
  dataset/wavs/ ─── raphael_NNN.wav clips
        │
        ▼ (consumed by)
  Piper TTS training pipeline
```

### Operational Notes

- **No systemd unit** is defined in the playbook—the harvester is run manually or via cron on the worker.
- **Incremental by design**: The `.sliced_raw.log` ensures that re-running the script only processes new or unprocessed segments.
- **No network ports** are opened; this is a purely batch/offline pipeline.
- **Idempotent**: Re-running the playbook will not overwrite existing WAV clips or corrupt the done log.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:02 PM EST.*
