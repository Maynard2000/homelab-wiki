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

This is a simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook populates it with four base64-encoded URLs (decoded at deploy time via `base64 -d`) pointing to specific segments from the English Dub source material.

### `harvest_dataset.py` — The Batch Pipeline

A self-contained Python 3 script that:

- **Parses** `sources.txt` into `(url, [ranges])` tuples, skipping comments and blanks.
- **Downloads** each video segment using `yt-dlp` / `ffmpeg` into the `raw/` directory.
- **Slices** raw audio into individual clips using ffmpeg silence detection, writing numbered `raphael_NNN.wav` files into `wavs/`.
- **Tracks progress** via `.sliced_raw.log` so re-runs are incremental—already-processed segments are skipped.
- **Auto-indexes** new clips by scanning existing `raphael_*.wav` filenames and continuing from the highest index.

### Directory Layout

```
/opt/raphael-tts/
├── scripts/
│   └── harvest_dataset.py
└── dataset/
    ├── sources.txt
    ├── .sliced_raw.log
    ├── raw/          ← intermediate downloads
    └── wavs/         ← final raphael_NNN.wav clips
```

---

## 3. How It Is Deployed & Wired Together

### Deployment Mechanism

The entire service is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

**Key playbook details:**

- **Target host:** `pi4-worker-01` (configurable via `target_worker` variable)
- **Privilege escalation:** `become: true` (runs as root to create `/opt` paths)
- **User context:** `raphael_user` defaults to `ansible_user` or `maynard`

### Task Flow (in order)

1. **Create directories** — `ansible.builtin.file` loop creates `dataset/`, `dataset/raw/`, and `dataset/wavs/` with correct ownership and `0755` mode.
2. **Populate `sources.txt`** — Decodes four base64-encoded YouTube URLs (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`) and writes the manifest with hardcoded time ranges per source.
3. **Deploy `harvest_dataset.py`** — Uses `ansible.builtin.copy` with inline content to write the Python script to `/opt/raphael-tts/scripts/`.

### Data Flow

```
sources.txt → harvest_dataset.py → raw/ (downloaded segments)
                                          ↓
                                   ffmpeg silence detection
                                          ↓
                                   wavs/raphael_NNN.wav
                                          ↓
                                   Piper TTS training pipeline
```

### Incremental Design

The `.sliced_raw.log` file acts as a checkpoint. On each run, the script compares what's already been processed against `sources.txt` and only harvests new segments. The `next_clip_index()` function scans existing WAV filenames to ensure numbering never collides, making the pipeline safe to re-run idempotently.

### No systemd Unit or Network Exposure

This service runs as a **manual batch job** (invoked via SSH or cron), not as a persistent daemon. It exposes no network ports and requires no systemd unit. Output WAV files are consumed downstream by the Piper TTS training process on the same node or copied to the model training host.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:38 AM EST.*
