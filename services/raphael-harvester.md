# Raphael Harvester Service

## Overview

The **Raphael Harvester Service** is a batch data-collection pipeline deployed on the homelab's Alpine worker node (`pi4-worker-01`). Its job is to download specific segments from YouTube videos, slice them into individual WAV clips using silence detection, and stage them as a training dataset for the Raphael Piper TTS voice model. It is entirely provisioned and managed through an Ansible playbook—no manual setup is required on the worker.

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
| **Done Log** | `/opt/raphael-tts/dataset/.sliced_raw.log` | Tracks which raw segments have already been processed (incremental runs) |

All files and directories are owned by the `raphael_user` (defaults to `maynard`, the Ansible user) with `0755` permissions.

---

## 2. What Each Component Does in Plain English

### `sources.txt` — The Source Manifest

This is a simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to pull. The playbook populates it with four sources:

| Source Variable | Content (decoded) | Time Ranges |
|---|---|---|
| `ep1_url_b64` | Episode 1 of the English dub | 5 segments (e.g., `00:03:25-00:04:45`, `00:09:40-00:11:45`, etc.) |
| `raphael_s2_clip_b64` | Season 2 clip featuring Raphael | 1 segment (`00:00:00-00:02:15`) |
| `ep2_url_b64` | Episode 2 of the English dub | 1 segment (`00:01:30-00:08:30`) |
| `s1_full_url_b64` | Full Season 1 episode | 5 segments spread across the episode |

URLs are stored as base64-encoded strings in the playbook variables and decoded at deploy time via `base64 -d`.

### `harvest_dataset.py` — The Batch Harvester & Slicer

This Python script is the workhorse. It performs three jobs in sequence:

1. **Parse sources** — Reads `sources.txt`, skipping comment lines (`#`) and blank lines, splitting each entry on the `|` delimiter into a URL and a list of time ranges.
2. **Download & slice** — For each time range, it downloads the relevant audio segment and uses `ffmpeg` silence detection to cut the raw audio into individual WAV clips. Each clip is named sequentially (`raphael_001.wav`, `raphael_002.wav`, …) by scanning the `wavs/` directory for the highest existing index.
3. **Track progress** — Writes completed raw segments to `.sliced_raw.log` so that subsequent runs skip already-processed entries, making the pipeline **incremental**.

The script uses only Python stdlib modules (`argparse`, `re`, `subprocess`, `pathlib`) plus `ffmpeg` as an external dependency—no pip packages required.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Flow

The playbook `deploy_raphael_harvester.yml` targets `pi4-worker-01` (overridable via `target_worker`) and runs with `become: true` (root privileges). It executes three tasks in order:

| Task | Module | What It Does |
|---|---|---|
| **Create directories** | `ansible.builtin.file` | Creates `dataset/`, `dataset/raw/`, and `dataset/wavs/` with a loop, setting owner/group to `raphael_user` and mode `0755`. |
| **Populate sources.txt** | `ansible.builtin.shell` | Decodes each base64 URL variable, writes the manifest via a heredoc (`INNER_EOF`), then `chown`s the file to `raphael_user`. |
| **Deploy harvester script** | `ansible.builtin.copy` | Writes `harvest_dataset.py` inline (heredoc-style `content:` block) to `/opt/raphael-tts/scripts/`, mode `0755`. |

### Data Flow

```
sources.txt ──▶ harvest_dataset.py ──▶ raw/ (intermediate)
                                           │
                                           ▼
                                    ffmpeg silence detection
                                           │
                                           ▼
                                    wavs/raphael_NNN.wav
                                           │
                                           ▼
                                    .sliced_raw.log (done marker)
```

1. The script reads `sources.txt` to get URLs and time ranges.
2. Raw audio segments land in `raw/`.
3. `ffmpeg` slices each segment at silence boundaries, producing numbered WAV files in `wavs/`.
4. Each processed segment is logged in `.sliced_raw.log` to prevent re-processing.

### Key Design Decisions

- **No systemd unit or cron job** — The harvester is run manually or on-demand; it is not a persistent service.
- **No network ports** — This is a batch script, not a network-facing service.
- **Base64 URL encoding** — Keeps YouTube URLs out of plaintext in the playbook, avoiding accidental exposure in logs or diffs.
- **Incremental by design** — The `.sliced_raw.log` and sequential clip indexing mean you can re-run the playbook or script safely without duplicating work.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:27 UTC.*
