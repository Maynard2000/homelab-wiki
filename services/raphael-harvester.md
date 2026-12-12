# Raphael Harvester Service

## Overview

The **Raphael Harvester Service** is a batch data-collection pipeline deployed on the homelab's Alpine worker node (`worker-01`). Its job is to download specific segments from YouTube videos, slice them into individual WAV clips using silence detection, and stage them as a training dataset for the **Raphael Piper TTS** voice model. It is entirely provisioned and managed through an Ansible playbook—no manual setup is required on the worker.

---

## 1. What Is Installed & Configured

| Component | Path / Location | Purpose |
|---|---|---|
| **Ansible Playbook** | `homelab-iac/playbooks/deploy_raphael_harvester.yml` | Orchestrates entire deployment |
| **Dataset Directory** | `/opt/raphael-tts/dataset/` | Root staging area for all artifacts |
| **Raw Audio Dir** | `/opt/raphael-tts/dataset/raw/` | Intermediate storage for downloaded audio |
| **WAV Output Dir** | `/opt/raphael-tts/dataset/wavs/` | Final sliced WAV clips for TTS training |
| **Sources Manifest** | `/opt/raphael-tts/dataset/sources.txt` | Maps YouTube URLs to time ranges |
| **Harvester Script** | `/opt/raphael-tts/scripts/harvest_dataset.py` | Python script: parse, download, slice |
| **Done Log** | `/opt/raphael-tts/dataset/.sliced_raw.log` | Tracks processed raw segments |

All files and directories are owned by `raphael_user` (defaults to `maynard`, the Ansible user) with `0755` permissions.

---

## 2. What Each Component Does in Plain English

### `sources.txt` — The Source Manifest

A simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook generates this file from base64-encoded URL variables (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`), decoding them at deploy time and writing the resolved URLs into the manifest.

The current manifest covers four source videos from the "English Dub Great Sage / Raphael" series:

- **EP1** — five segments (e.g., `00:03:25–00:04:45`, `00:09:40–00:11:45`, etc.)
- **S2 Clip** — one segment (`00:00:00–00:02:15`)
- **EP2** — one segment (`00:01:30–00:08:30`)
- **S1 Full** — five segments spanning the full episode (e.g., `00:50:00–00:56:00`, `09:08:00–09:20:00`, etc.)

### `harvest_dataset.py` — The Harvester & Slicer

A self-contained Python 3 script with three core functions:

1. **`parse_sources(path)`** — Reads `sources.txt`, skips comments and blank lines, splits each line on `|` to extract the URL and its list of time ranges.
2. **`next_clip_index()`** — Scans the `wavs/` directory for existing files matching `raphael_*.wav`, extracts the highest numeric index, and returns the next available number. This ensures clips are numbered sequentially without collisions across incremental runs.
3. **Download & Slice** — Uses `subprocess` to invoke `yt-dlp` (or similar) to download each segment, then `ffmpeg` with silence detection to split the raw audio into individual WAV clips. Each clip is named `raphael_<NNN>.wav` and written to the `wavs/` directory.

The script is **incremental**: it checks `.sliced_raw.log` to track which raw segments have already been processed, so re-running it only harvests new or unprocessed entries.

### Directory Layout

```
/opt/raphael-tts/
├── dataset/
│   ├── raw/              ← downloaded audio segments
│   ├── wavs/             ← final sliced clips (raphael_001.wav, ...)
│   ├── sources.txt       ← URL + time-range manifest
│   └── .sliced_raw.log   ← done-tracking log
└── scripts/
    └── harvest_dataset.py
```

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Flow

The playbook `deploy_raphael_harvester.yml` targets `worker-01` (configurable via `target_worker` variable) and runs with `become: true` (root privileges). It executes four tasks in sequence:

1. **Create directories** — Uses `ansible.builtin.file` in a loop to create `dataset/`, `dataset/raw/`, and `dataset/wavs/` with correct ownership and `0755` mode.
2. **Populate `sources.txt`** — Decodes the four base64 URL variables via `base64 -d`, then writes a heredoc to `sources.txt` with the resolved URLs and their time ranges. Ownership is set with `chown`.
3. **Deploy `harvest_dataset.py`** — Uses `ansible.builtin.copy` to write the Python script inline (content embedded in the playbook) to `/opt/raphael-tts/scripts/harvest_dataset.py` with `0755` mode.

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `worker-01` | Target host for deployment |
| `raphael_user` | `maynard` | File ownership user |
| `raphael_dir` | `/opt/raphael-tts` | Root install path |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset staging root |

### Data Flow

```
YouTube URLs (base64 vars)
  → Ansible decodes → sources.txt
    → harvest_dataset.py reads sources.txt
      → downloads raw segments → dataset/raw/
        → ffmpeg silence-slices → dataset/wavs/raphael_NNN.wav
          → logs progress → .sliced_raw.log
```

The final WAV clips in `dataset/wavs/` are consumed downstream by the **Piper TTS** training pipeline to fine-tune the Raphael voice model.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal: these WAV clips train a voice model that speaks like Raphael. |
| **IaC** | Infrastructure as Code | The entire harvester is defined in an Ansible playbook—no manual SSH setup needed. |
| **WAV** | Waveform Audio File Format | The output format for TTS training clips; uncompressed, high-quality audio. |
| **URL** | Uniform Resource Locator | Each source video is identified by its YouTube URL in the manifest. |
| **HH:MM:SS** | Hours:Minutes:Seconds | The timestamp format used to define which segments to extract from each video. |
| **Ansible** | (proper name) | The automation tool that provisions directories, writes config files, and deploys the script. |
| **base64** | Base-64 Encoding | URLs are stored base64-encoded in playbook variables to avoid special-character issues in YAML. |
| **ffmpeg** | (proper name) | The audio processing tool used for silence detection and WAV slicing. |
| **`become: true`** | Ansible privilege escalation | Runs the playbook tasks as root so it can create directories under `/opt/`. |
| **Incremental** | (concept) | The script tracks processed segments in `.sliced_raw.log` so re-runs only harvest new

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:28 PM EST.*
