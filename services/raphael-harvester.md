# Raphael Harvester Service

## Overview

The **Raphael Harvester Service** is a batch data-collection pipeline deployed on the homelab's Alpine worker node. Its job is to download specific segments from YouTube videos, slice them into individual WAV clips using silence detection, and stage them as a training dataset for the **Raphael Piper TTS** voice model. It is entirely provisioned and managed through an Ansible playbook—no manual setup is required on the worker.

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

### `harvest_dataset.py` — The Harvester & Slicer

A self-contained Python 3 script that performs three jobs in sequence:

1. **Parse** — Reads `sources.txt`, skipping comments and blank lines, and builds a list of `(url, [ranges])` tuples.
2. **Download** — For each source segment not already recorded in the done log, it invokes `yt-dlp` (via `subprocess`) to pull the specified time range into `/opt/raphael-tts/dataset/raw/`.
3. **Slice** — Runs `ffmpeg` silence detection on each raw file, splitting it into individual WAV clips named `raphael_NNN.wav` (sequentially numbered) and placing them in `/opt/raphael-tts/dataset/wavs/`. Processed raw files are appended to `.sliced_raw.log` so the script is **incremental**—re-running it only processes new or unprocessed segments.

The script uses `argparse` for optional CLI flags and relies on `pathlib.Path` for all filesystem operations.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is deployed via a single Ansible playbook targeting `worker-01` (configurable via the `target_worker` variable). The playbook runs with `become: true` (root privileges) and executes these tasks in order:

1. **Create directories** — A loop creates `dataset/`, `dataset/raw/`, and `dataset/wavs/` with correct ownership and `0755` permissions.
2. **Populate `sources.txt`** — A shell task decodes each base64 URL variable, strips trailing padding, and writes a heredoc-formatted manifest file. Ownership is set to `raphael_user`.
3. **Deploy the script** — The `ansible.builtin.copy` module writes `harvest_dataset.py` inline (no external file dependency) to `/opt/raphael-tts/scripts/` with executable permissions.

### Data Flow

```
sources.txt  ──▶  harvest_dataset.py  ──▶  raw/  ──▶  wavs/
     │                   │                              │
  URL + ranges      yt-dlp + ffmpeg          raphael_NNN.wav
                    (subprocess calls)        (TTS training input)
```

- **Input**: YouTube URLs with time ranges from `sources.txt`.
- **Intermediate**: Raw audio segments in `dataset/raw/`.
- **Output**: Numbered WAV clips in `dataset/wavs/`, ready for ingestion into the Piper TTS training pipeline.
- **State**: `.sliced_raw.log` acts as an idempotency guard—each raw file is processed exactly once.

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `worker-01` | Ansible host to deploy on |
| `raphael_user` | `maynard` | File ownership user |
| `raphael_dir` | `/opt/raphael-tts` | Root install path |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset staging root |

### External Dependencies

- **`yt-dlp`** — Must be installed on the worker node; used to download YouTube segments.
- **`ffmpeg`** — Must be installed on the worker node; used for silence detection and WAV slicing.
- **Python 3** — Standard library only (`argparse`, `re`, `subprocess`, `pathlib`); no pip packages required.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal of this pipeline—producing WAV training clips so Raphael can generate speech via Piper TTS. |
| **IaC** | Infrastructure as Code | The harvester is fully defined in an Ansible playbook; no manual SSH setup is needed. |
| **WAV** | Waveform Audio File Format | The output format for sliced clips; uncompressed audio ideal for ML training. |
| **CLI** | Command-Line Interface | The script uses `argparse` to accept optional flags from the command line. |
| **URL** | Uniform Resource Locator | Each source line references a YouTube URL to identify the video to download. |
| **ID** | Identifier | Used in the sequential `raphael_NNN` naming scheme to uniquely index each output clip. |
| **ML** | Machine Learning | The WAV dataset feeds into a Piper TTS model training run. |
| **API** | Application Programming Interface | Not directly used here, but the resulting dataset will be consumed by the TTS inference API. |

**Key Concepts:**

- **Incremental processing** — The `.sliced_raw.log` ensures the script never re-downloads or re-slices already-processed segments, making it safe to re-run idempotently.
- **Silence detection** — `ffmpeg` analyzes audio amplitude to find natural pauses, splitting continuous recordings into sentence-level clips suitable for TTS training pairs.
- **Base64 encoding** — YouTube URLs are stored as base64 strings in the playbook variables to avoid shell-escaping issues with special characters (`?`, `=`, `&`) in URLs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:41 AM EST.*
