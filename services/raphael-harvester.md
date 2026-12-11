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

A simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook generates this file from base64-encoded URL variables (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`), decodes them at deploy time, and writes the resolved URLs into the manifest.

The current manifest covers four source videos from the "English Dub Great Sage / Raphael" series with carefully selected time ranges totaling roughly 30+ minutes of speech.

### `harvest_dataset.py` — The Harvester Script

A Python 3 script that performs three jobs in sequence:

- **Parse**: Reads `sources.txt`, splits each line on `|` to extract the URL and its time ranges.
- **Download**: Invokes `yt-dlp` (via `subprocess`) to pull each specified segment from YouTube into the `raw/` directory.
- **Slice**: Uses `ffmpeg` silence detection to chop each raw audio file into individual WAV clips, writing them to `wavs/` with sequential names like `raphael_0001.wav`, `raphael_0002.wav`, etc.

The script is **incremental**—it maintains a `.sliced_raw.log` file to track which raw segments have already been processed, and it computes the next clip index by scanning existing `raphael_*.wav` files in the output directory. This means you can re-run it safely without duplicating work.

### Directory Layout

```
/opt/raphael-tts/
├── dataset/
│   ├── raw/          ← downloaded audio segments
│   ├── wavs/         ← final sliced clips (training input)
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
2. **Populate `sources.txt`** — Decodes the four base64 URL variables, writes the manifest with resolved URLs and hardcoded time ranges.
3. **Deploy `harvest_dataset.py`** — Copies the inline Python script to `/opt/raphael-tts/scripts/` with executable permissions.
4. *(Implicit)* The script is then run manually or via cron to begin harvesting.

### Data Flow

```
YouTube URLs (base64 vars)
        │
        ▼
  sources.txt ──► harvest_dataset.py
                        │
              ┌─────────┴─────────┐
              ▼                   ▼
         yt-dlp              ffmpeg
       (download)        (silence slice)
              │                   │
              ▼                   ▼
         raw/*.audio  ──►  wavs/raphael_NNNN.wav
                                    │
                                    ▼
                          Piper TTS Training
```

### Key Design Decisions

- **Base64 encoding of URLs** in playbook variables avoids shell-escaping issues with `?` and `=` characters in YouTube URLs.
- **Incremental processing** via the done log and sequential clip indexing means the pipeline is idempotent and resumable.
- **No systemd unit or network port** — this is a batch job, not a persistent service. It runs on-demand and exits.
- **No external dependencies beyond `yt-dlp` and `ffmpeg`**, both of which must be pre-installed on the Alpine worker.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal—these WAV clips train a voice model that gives Raphael its spoken personality. |
| **IaC** | Infrastructure as Code | The entire harvester is defined in an Ansible playbook, making it reproducible and version-controlled. |
| **WAV** | Waveform Audio File Format | The output format for TTS training clips; uncompressed and universally supported by ML tooling. |
| **CLI** | Command-Line Interface | `yt-dlp` and `ffmpeg` are invoked as CLI subprocesses from the Python script. |
| **YAML** | Yet Another Markup Language | The syntax used for the Ansible playbook and its variable definitions. |
| **B64** | Base64 Encoding | URLs are stored as base64 strings in playbook vars to avoid shell-escaping problems. |
| **Idempotent** | — | The script can be re-run safely; already-processed segments are skipped via the done log. |
| **Batch Job** | — | A one-shot task that runs to completion and exits, as opposed to a long-running daemon/service. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:08 AM EST.*
