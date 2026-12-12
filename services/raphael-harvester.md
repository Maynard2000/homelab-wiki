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

A simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook generates this file from base64-encoded URL variables (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`), decoding them at deploy time and writing the expanded URLs into the manifest.

The current manifest covers four source videos from the "English Dub Great Sage / Raphael" series with a total of roughly 18 distinct time-range segments.

### `harvest_dataset.py` — The Harvester Script

A self-contained Python 3 script that performs three jobs in sequence:

1. **Parse** — Reads `sources.txt`, splits each line on `|` to extract the URL and its comma-separated time ranges.
2. **Download** — For each URL/range pair not yet recorded in the done log, downloads and extracts the audio segment into `/opt/raphael-tts/dataset/raw/`.
3. **Slice** — Runs `ffmpeg` silence detection on each raw file, cutting it into individual `raphael_NNN.wav` clips in the `wavs/` directory. Clip indices are auto-incremented by scanning existing WAV filenames for the highest number.

The script uses `argparse` for CLI flags and `subprocess` to shell out to `ffmpeg` for audio processing. It is idempotent: re-running it skips any raw files already listed in `.sliced_raw.log`.

### `.sliced_raw.log` — The Idempotency Guard

A simple newline-delimited log file. Each line records a raw audio file that has already been sliced. On subsequent runs, the script checks this log before processing, preventing duplicate work and ensuring the pipeline can be safely re-run after adding new entries to `sources.txt`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is deployed via a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

**Target:** `worker-01` (configurable via `target_worker` variable).

**Execution order:**

1. **Create directories** — The playbook loops over three paths (`dataset/`, `dataset/raw/`, `dataset/wavs/`) and creates them with `ansible.builtin.file` in `directory` state, owned by `raphael_user`.
2. **Populate `sources.txt`** — A shell task decodes each base64 URL variable, then writes a heredoc into `sources.txt` with the expanded URLs and their time ranges. Ownership is set with `chown`.
3. **Deploy `harvest_dataset.py`** — The script content is embedded directly in the playbook via `ansible.builtin.copy` with an inline `content` block. It lands at `/opt/raphael-tts/scripts/harvest_dataset.py` with mode `0755`.

### Data Flow

```
sources.txt  ──▶  harvest_dataset.py  ──▶  raw/  ──▶  ffmpeg slice  ──▶  wavs/
                   (parse + download)         (intermediate)              (final clips)
                       │                                                        │
                       └──── .sliced_raw.log (idempotency check) ◀────────────┘
```

### Key Design Decisions

- **Base64-encoded URLs in variables** — Keeps raw YouTube URLs out of plain-text playbook diffs while still being fully resolved at deploy time.
- **Inline script content** — The Python script lives entirely inside the playbook rather than in a separate file, making the playbook self-contained and the deployment atomic.
- **No systemd unit** — The harvester is run manually (or via cron) rather than as a persistent service. It is a batch job, not a daemon.
- **No network ports** — The service is purely file-based. It reads from the internet (YouTube) and writes to the local filesystem. No inbound or outbound ports are configured beyond standard HTTPS for video downloads.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal of this pipeline—producing WAV training clips so Piper can learn to speak in Raphael's voice. |
| **IaC** | Infrastructure as Code | The harvester is defined entirely in an Ansible playbook, making it reproducible and version-controlled. |
| **WAV** | Waveform Audio File Format | The output format for each sliced clip; uncompressed audio ideal for TTS training. |
| **CLI** | Command-Line Interface | The harvester script uses `argparse` to accept flags from the command line. |
| **URL** | Uniform Resource Locator | Each source entry points to a YouTube video via URL. |
| **Heredoc** | Here-Document | A shell technique used in the playbook to write multi-line content (the sources manifest) in a single task. |
| **Idempotent** | — | The script can be re-run safely; already-processed files are skipped via the done log. Critical for batch pipelines that may be triggered multiple times. |
| **`ffmpeg`** | — | The external tool used for silence detection and audio slicing. Not an acronym, but essential to understand as the slicing engine. |
| **Ansible** | — | The automation tool that provisions directories, writes config files, and deploys the script—no SSH-and-hope required. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:21 AM EST.*
