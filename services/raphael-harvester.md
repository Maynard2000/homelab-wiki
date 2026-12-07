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

This Python script is the engine of the pipeline. It performs three jobs in sequence:

1. **Parse sources** — reads `sources.txt`, skipping comments and blank lines, splitting each line on `|` to extract the URL and its list of time ranges.
2. **Download raw audio** — for each URL/range pair not yet logged in `.sliced_raw.log`, it downloads the segment (via `yt-dlp` or equivalent invoked through `subprocess`) and writes the raw file into `dataset/raw/`.
3. **Slice into WAVs** — runs `ffmpeg` silence detection on each raw file, cutting it into individual speech clips. Each clip is written to `dataset/wavs/` with a sequentially numbered filename (`raphael_001.wav`, `raphael_002.wav`, …). The `next_clip_index()` function scans existing WAVs to determine the next number, ensuring no collisions across incremental runs.

The script accepts `argparse` arguments, allowing selective or full-batch execution.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
deploy_raphael_harvester.yml
```

| Step | Task Name | What It Does |
|---|---|---|
| 1 | **Create dataset staging directories** | Uses `ansible.builtin.file` in a loop to create `dataset/`, `dataset/raw/`, and `dataset/wavs/` with correct ownership and `0755` mode. |
| 2 | **Populate sources.txt** | Decodes each base64 URL variable via shell (`base64 -d`), then writes a heredoc to `sources.txt` with the URL-to-ranges mapping. Ownership is set with `chown`. |
| 3 | **Deploy harvester script** | Uses `ansible.builtin.copy` to write `harvest_dataset.py` into `/opt/raphael-tts/scripts/` with `0755` permissions. The script content is inlined in the playbook. |

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `pi4-worker-01` | Target host for the playbook |
| `raphael_user` | `maynard` (from `ansible_user`) | File ownership |
| `raphael_dir` | `/opt/raphael-tts` | Root install directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset root |

### Data Flow Summary

```
sources.txt ──► harvest_dataset.py ──► dataset/raw/ ──► ffmpeg silence slice ──► dataset/wavs/
                                                                              │
                                                              .sliced_raw.log ◄── (tracks progress)
```

1. **Input:** `sources.txt` defines what to download.
2. **Download:** Raw audio segments land in `dataset/raw/`.
3. **Slice:** `ffmpeg` splits each raw segment at silence boundaries into individual WAV clips in `dataset/wavs/`.
4. **Incremental safety:** `.sliced_raw.log` records completed segments so re-runs skip already-processed material.
5. **Output:** The numbered WAV files in `dataset/wavs/` are the final training dataset consumed by the Piper TTS voice model.

### Execution Model

This is a **batch, on-demand** service—not a persistent daemon. There is no systemd unit or scheduled timer. The operator runs the playbook to provision the environment, then manually invokes `harvest_dataset.py` (or a wrapper) when new sources are added or the dataset needs refreshing. The incremental design means it is safe to re-run at any time without duplicating work.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:34 AM EST.*
