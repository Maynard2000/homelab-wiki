# Raphael Harvester Service

## Overview

The **Raphael Harvester Service** is a batch data-collection pipeline deployed on the homelab's Alpine worker node (`worker-01`). Its job is to download specific segments from YouTube videos, slice them into individual WAV clips using silence detection, and stage them as a training dataset for the Raphael Piper TTS voice model. It is entirely provisioned and managed through an Ansible playbook—no manual setup is required on the worker.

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

### `harvest_dataset.py` — The Harvester Script

A Python 3 script that performs three jobs in sequence:

1. **Parse sources** — Reads `sources.txt`, skipping comments and blank lines, splitting each line on `|` to extract the URL and its list of time ranges.
2. **Download & slice** — For each unprocessed segment, downloads the audio via `yt-dlp` (or similar), then uses `ffmpeg` silence detection to cut the segment into individual WAV clips.
3. **Track progress** — Records completed raw files in `.sliced_raw.log` so re-runs are incremental and idempotent.

Output clips are named sequentially (`raphael_001.wav`, `raphael_002.wav`, …) by scanning the `wavs/` directory for the highest existing index.

### The Ansible Playbook — `deploy_raphael_harvester.yml`

The playbook targets `worker-01` (configurable via `target_worker` inventory variable) and runs with `become: true` (root privileges). It executes four tasks:

- **Create directories** — Ensures `dataset/`, `dataset/raw/`, and `dataset/wavs/` exist with correct ownership.
- **Populate `sources.txt`** — Decodes base64 URLs, writes the manifest with hardcoded time ranges for the English Dub Great Sage / Raphael segments.
- **Deploy the script** — Copies `harvest_dataset.py` into `/opt/raphael-tts/scripts/` with executable permissions.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Ansible Control Node
  └─ playbook: deploy_raphael_harvester.yml
       └─ SSH → worker-01 (Alpine)
            ├─ mkdir /opt/raphael-tts/dataset/{raw,wavs}
            ├─ write sources.txt (base64-decoded URLs)
            └─ copy harvest_dataset.py → /opt/raphael-tts/scripts/
```

### Data Flow at Runtime

```
sources.txt
  → harvest_dataset.py parses URL + ranges
    → downloads raw audio → /opt/raphael-tts/dataset/raw/
      → ffmpeg silence-detect slices → /opt/raphael-tts/dataset/wavs/raphael_NNN.wav
        → logs completion → .sliced_raw.log
```

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `worker-01` | Target host for deployment |
| `raphael_user` | `maynard` | File ownership user |
| `raphael_dir` | `/opt/raphael-tts` | Root install path |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset staging root |

### Source Segments Configured

The playbook currently maps four YouTube sources with specific time ranges totaling roughly 30+ minutes of speech material across multiple episodes and clips, covering the English Dub Great Sage / Raphael character dialogue needed for voice model training.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal—these WAV clips train the Piper TTS model to speak as Raphael |
| **IaC** | Infrastructure as Code | The entire harvester is defined in an Ansible playbook, not set up by hand |
| **SSH** | Secure Shell | Ansible uses SSH to remotely provision the Alpine worker node |
| **WAV** | Waveform Audio File Format | The output format—uncompressed audio ideal for ML training pipelines |
| **IDC** | Idempotent Configuration | Re-running the playbook won't duplicate work; the done log ensures incremental processing |
| **CLI** | Command-Line Interface | The harvester script is invoked manually or via cron from the command line |
| **ML** | Machine Learning | The WAV dataset feeds a voice-cloning/training pipeline |
| **B64** | Base64 Encoding | URLs are stored base64-encoded in playbook vars to avoid plaintext in git history |
| **FFmpeg** | FFmpeg (recursive acronym) | The tool used for silence detection and audio slicing into individual clips |

**Why this matters:** The harvester is the upstream data pipeline for Raphael's voice. Without clean, properly sliced WAV segments, the TTS model can't learn the character's speech patterns. The IaC approach means any worker can be reprovisioned from scratch with a single `ansible-playbook` command.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:40 AM EST.*
