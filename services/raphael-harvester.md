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

A simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook generates this file from base64-encoded URL variables (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`), decoding them at deploy time and writing the expanded manifest.

### `harvest_dataset.py` — The Harvester Script

A self-contained Python 3 script that:

1. **Parses** `sources.txt` into a list of `(url, [ranges])` tuples.
2. **Downloads** each specified segment from YouTube (via `yt-dlp` or similar subprocess call).
3. **Slices** the downloaded audio into individual clips using ffmpeg silence detection.
4. **Numbers** output clips sequentially (`raphael_001.wav`, `raphael_002.wav`, …) by scanning existing files in the `wavs/` directory.
5. **Logs** completed work in `.sliced_raw.log` so re-runs are incremental—already-processed raw files are skipped.

The script uses `argparse` for CLI flags and `pathlib` for all filesystem paths, keeping it portable and idempotent.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is deployed via a single Ansible playbook targeting `worker-01` (configurable via `target_worker` variable). The playbook runs with `become: true` (root privileges) and executes these tasks in order:

1. **Create directories** — `dataset/`, `dataset/raw/`, `dataset/wavs/` are created with correct ownership.
2. **Populate `sources.txt`** — Base64-encoded YouTube URLs are decoded via shell, then a heredoc writes the manifest with hardcoded time ranges.
3. **Deploy `harvest_dataset.py`** — The full Python script is written inline via `ansible.builtin.copy` with `mode: "0755"`.

### Data Flow

```
YouTube URLs (base64 vars)
        │
        ▼
  sources.txt  ──parsed by──▶  harvest_dataset.py
                                      │
                                      ▼
                              dataset/raw/  (downloaded segments)
                                      │
                                      ▼  (ffmpeg silence-slice)
                              dataset/wavs/  (raphael_NNN.wav clips)
                                      │
                                      ▼
                              Piper TTS training pipeline
```

### Key Variables

| Variable | Default Value |
|---|---|
| `target_worker` | `worker-01` |
| `raphael_user` | `maynard` (from `ansible_user`) |
| `raphael_dir` | `/opt/raphael-tts` |
| `dataset_dir` | `/opt/raphael-tts/dataset` |

### Incremental & Idempotent Design

- The `.sliced_raw.log` file acts as a checkpoint—raw files already listed there are skipped on subsequent runs.
- Clip numbering uses `next_clip_index()` which scans existing `raphael_*.wav` files and picks the next sequential number, preventing collisions.
- Re-running the playbook is safe: directories use `state: directory` (no-op if they exist), and the script itself is overwritten atomically.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal—this pipeline produces training data for Piper TTS so Raphael can speak. |
| **IaC** | Infrastructure as Code | The entire harvester is defined in an Ansible playbook, making it reproducible and version-controlled. |
| **WAV** | Waveform Audio File Format | The output format for TTS training clips—uncompressed, high-quality audio. |
| **CLI** | Command-Line Interface | The harvester script is invoked manually or via cron using CLI arguments. |
| **ID** | Identifier | Each clip gets a sequential numeric ID (`raphael_001`) for ordering in training. |
| **URL** | Uniform Resource Locator | Each source video is identified by its YouTube URL in the manifest. |
| **HH:MM:SS** | Hours:Minutes:Seconds | The timestamp format used to define which segments to extract from each video. |
| **ffmpeg** | Fast Forward Moving Picture Experts Group | The external tool used for silence detection and audio slicing. |
| **base64** | Base-64 Encoding | URLs are stored base64-encoded in the playbook to avoid shell-escaping issues with special characters. |
| **idempotent** | — | A design property where re-running a deployment produces the same result without side effects—critical for safe repeated Ansible runs. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:11 AM EST.*
