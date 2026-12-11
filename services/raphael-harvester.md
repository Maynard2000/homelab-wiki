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

A simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook generates this file from base64-encoded URL variables (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`), decoding them at deploy time and writing the expanded manifest via a heredoc.

### `harvest_dataset.py` — The Harvester Script

A self-contained Python 3 script that:

1. **Parses** `sources.txt` into a list of `(url, [ranges])` tuples.
2. **Downloads** each specified segment from YouTube (via `yt-dlp` or similar invoked through `subprocess`).
3. **Slices** the downloaded audio into individual clips using ffmpeg silence detection.
4. **Numbers** output clips sequentially (`raphael_0001.wav`, `raphael_0002.wav`, …) by scanning existing files in the `wavs/` directory.
5. **Logs** completed work to `.sliced_raw.log` so re-runs are incremental—already-processed raw files are skipped.

The script accepts `argparse` flags for dry-run or selective execution.

### `.sliced_raw.log` — The Idempotency Guard

A simple newline-delimited log of raw filenames already processed. On each run the script checks this log before downloading or slicing, making the pipeline safe to re-run without duplicating work.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Ansible Control Node
  └─ playbook: deploy_raphael_harvester.yml
       ├─ Task 1: Create directories (dataset/, raw/, wavs/)
       ├─ Task 2: Decode base64 URLs → write sources.txt
       └─ Task 3: Copy harvest_dataset.py to /opt/raphael-tts/scripts/
```

The playbook targets `worker-01` by default (overridable via `target_worker` inventory variable) and runs with `become: true` (root privileges) to write under `/opt/`.

### Data Flow at Runtime

```
sources.txt
    │
    ▼
harvest_dataset.py ──► downloads segments ──► /opt/raphael-tts/dataset/raw/
    │                                              │
    │   ffmpeg silence detection                  │
    ▼                                              ▼
raphael_NNNN.wav  ◄────────────────────── sliced clips
    │
    ▼
/opt/raphael-tts/dataset/wavs/  ──► consumed by Piper TTS training
```

### Key Variables (Playbook)

| Variable | Default / Value |
|---|---|
| `target_worker` | `worker-01` |
| `raphael_user` | `maynard` (from `ansible_user`) |
| `raphael_dir` | `/opt/raphael-tts` |
| `dataset_dir` | `/opt/raphael-tts/dataset` |

### No Systemd Unit or Persistent Service

This is a **batch pipeline**, not a daemon. It is invoked manually or via cron on the worker node. There is no systemd unit file—execution is on-demand.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal—these WAV clips train the Piper voice model so Raphael can speak. |
| **IaC** | Infrastructure as Code | The entire harvester is defined in an Ansible playbook, making it reproducible and version-controlled. |
| **WAV** | Waveform Audio File Format | The uncompressed audio format required for high-quality TTS training data. |
| **CLI** | Command-Line Interface | The harvester script is invoked from the command line with argparse flags. |
| **URL** | Uniform Resource Locator | Each source line references a YouTube URL to identify the video to download. |
| **HH:MM:SS** | Hours:Minutes:Seconds | The timestamp format used in `sources.txt` to define precise segment boundaries. |
| **B64** | Base64 Encoding | YouTube URLs are stored base64-encoded in playbook variables to avoid shell-escaping issues. |
| **Idempotent** | (adj.) | The `.sliced_raw.log` ensures re-running the script doesn't duplicate work—a core IaC principle. |
| **Batch Pipeline** | — | A one-shot data processing job (not a long-running service), typical in ML data prep workflows. |
| **Silence Detection** | — | An ffmpeg technique that finds pauses in audio to automatically split continuous recordings into individual utterances. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:56 PM EST.*
