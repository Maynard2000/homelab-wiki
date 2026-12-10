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

This is a simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook populates it with four base64-encoded URLs (decoded at deploy time) pointing to English Dub segments from the Great Sage / Raphael source material.

### `harvest_dataset.py` — The Batch Harvester & Slicer

A self-contained Python 3 script that:

- **Parses** `sources.txt` into a list of `(url, [ranges])` tuples.
- **Downloads** each segment via `yt-dlp` into the `raw/` directory.
- **Slices** each raw file into individual WAV clips using `ffmpeg` silence detection, writing them to `wavs/` with sequential names like `raphael_001.wav`.
- **Tracks progress** via `.sliced_raw.log` so re-runs skip already-processed segments (incremental operation).

### Directory Layout

```
/opt/raphael-tts/
├── scripts/
│   └── harvest_dataset.py
└── dataset/
    ├── sources.txt
    ├── .sliced_raw.log
    ├── raw/          ← intermediate downloads
    └── wavs/         ← final TTS training clips
```

---

## 3. How It Is Deployed & Wired Together

### Deployment Target

| Node | Role |
|---|---|
| `pi4-worker-01` | Alpine worker (default target) |

The playbook targets `{{ target_worker | default('pi4-worker-01') }}`, allowing override via inventory or `--extra-vars`.

### Ansible Playbook Flow

The playbook `deploy_raphael_harvester.yml` executes these tasks in order:

1. **Create directories** — Ensures `dataset/`, `dataset/raw/`, and `dataset/wavs/` exist with correct ownership (`raphael_user:raphael_user`, mode `0755`).
2. **Populate `sources.txt`** — Decodes four base64-encoded YouTube URLs (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`) and writes them with their time-range mappings into the manifest file.
3. **Deploy `harvest_dataset.py`** — Copies the inline Python script to `/opt/raphael-tts/scripts/` with executable permissions.

### Data Flow

```
YouTube URLs + time ranges
        │
        ▼
  yt-dlp download → raw/
        │
        ▼
  ffmpeg silence detect → wavs/raphael_NNN.wav
        │
        ▼
  Piper TTS training pipeline (downstream)
```

### Key Design Decisions

- **Base64 encoding** of URLs in the playbook avoids shell-escaping issues with `&` and `=` characters in YouTube query strings.
- **Incremental processing** via `.sliced_raw.log` means the script is safe to re-run; it skips segments already sliced.
- **Sequential clip naming** (`raphael_001.wav`, `raphael_002.wav`, …) is computed by scanning existing files in `wavs/` for the highest index, ensuring no collisions on re-runs.
- **No systemd unit or cron job** is provisioned by this playbook—the harvester is run manually or triggered on-demand after dataset sources are updated.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:56 PM EST.*
