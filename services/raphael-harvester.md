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

A simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook generates this file from base64-encoded URL variables (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`), decoding them at deploy time so raw URLs never appear in plaintext in the playbook source.

### `harvest_dataset.py` — The Harvester Script

A self-contained Python 3 script that performs three jobs in sequence:

1. **Parse** — Reads `sources.txt`, skipping comments and blank lines, splitting each line on `|` to extract the URL and its time-range list.
2. **Download** — Invokes `yt-dlp` (via `subprocess`) to pull each specified segment from YouTube into the `raw/` directory.
3. **Slice** — Runs `ffmpeg` with silence detection to chop each raw file into individual WAV clips, writing them to `wavs/` with sequential names like `raphael_0001.wav`, `raphael_0002.wav`, etc.

The script is **incremental**: it maintains a `.sliced_raw.log` file that records which raw files have already been processed, so re-running the playbook or script never duplicates work. It also auto-detects the next clip index by scanning existing `raphael_*.wav` files, ensuring no filename collisions.

### Directory Layout

```
/opt/raphael-tts/
├── dataset/
│   ├── raw/          ← downloaded intermediate audio
│   ├── wavs/         ← final sliced clips (training input)
│   ├── sources.txt   ← URL + time-range manifest
│   └── .sliced_raw.log  ← idempotency tracker
└── scripts/
    └── harvest_dataset.py
```

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

The entire service is provisioned via a single Ansible playbook:

- **Playbook**: `deploy_raphael_harvester.yml`
- **Target**: `worker-01` (configurable via `target_worker` variable)
- **Privilege escalation**: `become: true` (runs as root)

The playbook executes three tasks in order:

1. **Create directories** — Uses `ansible.builtin.file` in a loop to create `dataset/`, `dataset/raw/`, and `dataset/wavs/` with correct ownership and `0755` permissions.
2. **Populate `sources.txt`** — Decodes four base64-encoded YouTube URLs, writes them into a heredoc with their associated time ranges, and sets ownership.
3. **Deploy the script** — Uses `ansible.builtin.copy` to write `harvest_dataset.py` inline (content embedded directly in the playbook), making the playbook fully self-contained with no external file dependencies.

### Data Flow

```
YouTube URLs (base64 in playbook vars)
        │
        ▼
  sources.txt  ──parsed by──▶  harvest_dataset.py
                                      │
                                      ▼
                              yt-dlp downloads
                                      │
                                      ▼
                              raw/ (intermediate files)
                                      │
                                      ▼
                              ffmpeg silence-slicer
                                      │
                                      ▼
                              wavs/ (raphael_NNNN.wav)
                                      │
                                      ▼
                              Piper TTS training pipeline
```

### Key Design Decisions

- **No systemd unit or cron job** — The harvester is run manually or on-demand, not as a persistent service. This is a batch job, not a daemon.
- **No network ports** — The service is purely file-based; it communicates with the outside world only through `yt-dlp` and `ffmpeg` subprocess calls.
- **Idempotent by design** — The `.sliced_raw.log` and auto-incrementing clip index mean the script can be safely re-run without duplicating downloads or overwriting existing clips.
- **Base64 URL encoding** — YouTube URLs are stored as base64 strings in playbook variables, keeping the manifest clean and avoiding shell-escaping issues with `?` and `=` characters in URLs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal of this pipeline—producing WAV training data so Piper can synthesize Raphael's voice. |
| **IaC** | Infrastructure as Code | The entire harvester is defined in an Ansible playbook, making deployment reproducible and version-controlled. |
| **WAV** | Waveform Audio File Format | The uncompressed audio format required as input for Piper TTS training. |
| **CLI** | Command-Line Interface | `yt-dlp` and `ffmpeg` are invoked as CLI subprocesses from the Python script. |
| **YAML** | Yet Another Markup Language | The format of the Ansible playbook that defines all deployment tasks. |
| **SSH** | Secure Shell | Ansible uses SSH to connect to `worker-01` and execute the playbook tasks remotely. |
| **ID** | Identifier | The sequential numbering in `raphael_NNNN.wav` filenames acts as a unique clip identifier. |
| **API** | Application Programming Interface | Not directly used here, but `yt-dlp` internally uses YouTube's API to resolve video streams. |
| **Base64** | Base64 Encoding Scheme | A binary-to-text encoding used to safely store YouTube URLs in YAML variables without shell-escaping problems. |
| **Idempotent** | (adj.) | A system property where running an operation multiple times produces the same result as running it once—critical for safe re-deployment. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:32 PM EST.*
