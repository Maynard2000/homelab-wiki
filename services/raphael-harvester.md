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

A simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook generates this file from base64-encoded URL variables (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`), decoding them at deploy time and writing the expanded manifest.

The current manifest covers segments from the "English Dub Great Sage / Raphael" source videos, with multiple time-range slices per URL to capture distinct dialogue passages.

### `harvest_dataset.py` — The Harvester Script

A self-contained Python 3 script that performs three jobs in sequence:

1. **Parse** — Reads `sources.txt`, splitting each line into a URL and its list of time ranges.
2. **Download** — Pulls the specified segments from YouTube (via `yt-dlp` or similar) into `/opt/raphael-tts/dataset/raw/`.
3. **Slice** — Uses `ffmpeg` silence detection to cut each raw segment into individual WAV clips, naming them sequentially (`raphael_001.wav`, `raphael_002.wav`, …) and writing them to `/opt/raphael-tts/dataset/wavs/`.

The script is **incremental**: it maintains a done log (`.sliced_raw.log`) and checks existing WAV filenames to determine the next clip index, so re-running it never duplicates work.

### Directory Layout

```
/opt/raphael-tts/
├── dataset/
│   ├── raw/          ← downloaded audio segments
│   ├── wavs/         ← final sliced clips (raphael_NNN.wav)
│   ├── sources.txt   ← URL + time-range manifest
│   └── .sliced_raw.log  ← idempotency tracker
└── scripts/
    └── harvest_dataset.py
```

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy_raphael_harvester.yml` targets `worker-01` (configurable via the `target_worker` variable) and runs with `become: true` (root privileges). It executes four tasks in order:

1. **Create directories** — Ensures `dataset/`, `dataset/raw/`, and `dataset/wavs/` exist with correct ownership and `0755` permissions.
2. **Populate `sources.txt`** — Decodes the four base64-encoded URL variables, writes the manifest via a heredoc, and sets ownership.
3. **Deploy `harvest_dataset.py`** — Copies the inline Python script to `/opt/raphael-tts/scripts/` with executable permissions.
4. *(Implicit)* — The operator then runs the script manually or via cron on the worker.

### Data Flow

```
YouTube URLs (base64 vars)
        │
        ▼  (Ansible decode + heredoc)
   sources.txt
        │
        ▼  (harvest_dataset.py parse)
   yt-dlp / ffmpeg download
        │
        ▼
   dataset/raw/  (intermediate audio)
        │
        ▼  (ffmpeg silence-slice)
   dataset/wavs/  (raphael_NNN.wav clips)
        │
        ▼
   Piper TTS training pipeline
```

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `worker-01` | Ansible host target |
| `raphael_user` | `maynard` | File ownership |
| `raphael_dir` | `/opt/raphael-tts` | Root install path |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset root |

### No systemd Unit or Network Exposure

The harvester is **not** a long-running service. It has no systemd unit, no open ports, and no reverse-proxy integration. It is a one-shot batch job invoked on demand. The output WAV files are consumed downstream by the Piper TTS training workflow.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal—these WAV clips train the Raphael voice model |
| **IaC** | Infrastructure as Code | The entire setup is declarative via Ansible; no manual SSH needed |
| **WAV** | Waveform Audio File Format | The output format for TTS training clips; uncompressed PCM audio |
| **URL** | Uniform Resource Locator | Each source video is identified by its YouTube URL |
| **YAML** | Yet Another Markup Language | The syntax used for Ansible playbooks |
| **PCM** | Pulse-Code Modulation | The raw audio encoding inside WAV files, required by Piper |
| **Cron** | Clock/daemon command runner | Could be used to schedule periodic harvest runs (not currently configured) |
| **Heredoc** | Here-Document | Shell technique used in the playbook to write multi-line `sources.txt` content |
| **Base64** | Binary-to-text encoding (64 chars) | URLs are stored base64-encoded in playbook vars to avoid special-character issues in YAML |
| **Idempotent** | — | The script checks its done log and existing files so re-runs don't duplicate work |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:42 PM EST.*
