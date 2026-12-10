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

This is a simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook generates this file from base64-encoded URL variables (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`), decoding them at deploy time and writing the resolved URLs into the manifest.

### `harvest_dataset.py` — The Batch Pipeline

A self-contained Python 3 script that:

- **Parses** `sources.txt` into a list of `(url, [ranges])` tuples.
- **Downloads** each segment via `yt-dlp` into the `raw/` directory.
- **Slices** raw audio into individual clips using `ffmpeg` silence detection, writing numbered `raphael_NNN.wav` files into `wavs/`.
- **Tracks progress** via `.sliced_raw.log` so re-runs skip already-processed segments (incremental/idempotent).
- **Auto-indexes** new clips by scanning existing `raphael_*.wav` filenames and continuing from the highest index.

### Directory Layout

```
/opt/raphael-tts/
├── scripts/
│   └── harvest_dataset.py
└── dataset/
    ├── sources.txt
    ├── .sliced_raw.log
    ├── raw/          ← intermediate downloads
    └── wavs/         ← final TTS-ready clips
```

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

The entire service is deployed via a single Ansible playbook:

```
ansible-playbook homelab-iac/playbooks/deploy_raphael_harvester.yml \
  -e "target_worker=worker-01"
```

| Setting | Value |
|---|---|
| **Target Host** | `worker-01` (default) |
| **Privilege Escalation** | `become: true` (root) |
| **Owner User** | `maynard` (from `ansible_user`) |

### Playbook Task Flow

1. **Create directories** — Ensures `dataset/`, `dataset/raw/`, and `dataset/wavs/` exist with correct ownership and `0755` mode.
2. **Populate `sources.txt`** — Decodes base64 URL variables, writes the manifest with four source entries and their time-range segments.
3. **Deploy `harvest_dataset.py`** — Copies the Python script into `/opt/raphael-tts/scripts/` with executable permissions.

### Data Flow

```
YouTube URLs + time ranges
        │
        ▼
  sources.txt (manifest)
        │
        ▼
  yt-dlp download → raw/ (intermediate audio)
        │
        ▼
  ffmpeg silence-slice → wavs/raphael_NNN.wav
        │
        ▼
  .sliced_raw.log (progress tracking)
```

### Key Design Decisions

- **No systemd unit** — The harvester is run manually or on-demand; it is not a persistent daemon.
- **No network ports** — This is a purely file-based batch pipeline with no exposed services.
- **Idempotent re-runs** — The done log ensures that running the script multiple times won't re-download or re-slice already-processed segments.
- **Base64 URL encoding** — Source URLs are stored base64-encoded in the playbook variables, decoded at runtime via shell `base64 -d`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:25 PM EST.*
