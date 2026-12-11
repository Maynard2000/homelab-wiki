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
| **Done Log** | `/opt/raphael-tts/dataset/.sliced_raw.log` | Tracks which raw segments have already been processed |

All files and directories are owned by `raphael_user` (defaults to `maynard`, the Ansible user) with `0755` permissions.

---

## 2. What Each Component Does in Plain English

### `sources.txt` — The Source Manifest

This is a simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook populates it from four base64-encoded variables (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`), decoding them at deploy time. The sources correspond to segments from the English Dub of *The Great Sage* / Raphael anime series.

### `harvest_dataset.py` — The Harvester & Slicer

A self-contained Python 3 script that:

- **Parses** `sources.txt` line-by-line, splitting on `|` to extract the URL and time ranges.
- **Downloads** each segment (via `yt-dlp` or similar) into `/opt/raphael-tts/dataset/raw/`.
- **Slices** the raw audio into individual WAV clips using ffmpeg silence detection, writing numbered files (`raphael_0001.wav`, `raphael_0002.wav`, …) into `/opt/raphael-tts/dataset/wavs/`.
- **Tracks progress** via `.sliced_raw.log` so re-runs skip already-processed segments (incremental/idempotent behavior).
- **Auto-indexes** clip numbers by scanning existing `raphael_*.wav` files and continuing from the highest index + 1.

### Directory Layout

```
/opt/raphael-tts/
├── dataset/
│   ├── raw/          ← downloaded intermediate audio
│   ├── wavs/         ← final sliced clips for TTS training
│   ├── sources.txt   ← URL + time-range manifest
│   └── .sliced_raw.log  ← idempotency tracker
└── scripts/
    └── harvest_dataset.py
```

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

The entire service is provisioned via a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

**Target host:** `worker-01` (default, overridable via `target_worker` variable in `inventory.ini`).

**Privilege escalation:** `become: true` (runs as root for directory creation and package installation).

### Playbook Task Flow

1. **Create directories** — A loop creates `dataset/`, `dataset/raw/`, and `dataset/wavs/` with correct ownership (`maynard:maynard`) and mode `0755`.
2. **Populate `sources.txt`** — A shell task decodes the four base64-encoded YouTube URLs, writes them into `sources.txt` with their associated time ranges using a heredoc, then `chown`s the file.
3. **Deploy `harvest_dataset.py`** — The script content is embedded directly in the playbook via `ansible.builtin.copy` with an inline `content:` block, ensuring the script is always in sync with the IaC repo.

### Data Flow

```
sources.txt  ──▶  harvest_dataset.py  ──▶  raw/  ──▶  wavs/
     │                    │                              │
  URL + ranges      yt-dlp download         ffmpeg silence-slice
                    into raw/               into numbered WAVs
```

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `worker-01` | Ansible host to deploy on |
| `raphael_user` | `maynard` | File ownership user |
| `raphael_dir` | `/opt/raphael-tts` | Root install path |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset staging root |

### Operational Notes

- **No systemd unit** is created—the harvester is run manually or on-demand (e.g., via SSH or a cron job added separately).
- **No network ports** are opened; this is a pure batch pipeline with no listening service.
- **Idempotent**: re-running the script skips segments already recorded in `.sliced_raw.log`, making it safe to invoke repeatedly as new sources are added to `sources.txt`.
- **No external dependencies beyond** `yt-dlp` and `ffmpeg`, which must be available on the Alpine worker (typically installed via `apk` in a prior playbook or base image).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:37 PM EST.*
