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

This Python script is the engine of the pipeline. It performs three stages:

1. **Parse sources** — Reads `sources.txt`, skipping comments and blank lines, splitting each line on `|` to extract the URL and its list of time ranges.
2. **Download raw audio** — For each URL/range pair, downloads the specified segment from YouTube into the `raw/` directory (using `subprocess` to shell out to a download tool).
3. **Slice into WAV clips** — Runs `ffmpeg` silence detection on each raw file, cutting it into individual `raphael_NNN.wav` clips in the `wavs/` directory. Clip indices are assigned sequentially by scanning existing WAV files and picking the next available number.

The script uses an **incremental done-log** (`.sliced_raw.log`) so that re-running it skips segments that have already been processed—making it safe to run repeatedly as new sources are added.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

| Step | Task Name | What It Does |
|---|---|---|
| 1 | **Create dataset staging directories** | Creates `/opt/raphael-tts/dataset/`, `raw/`, and `wavs/` with correct ownership and `0755` permissions via a loop over `ansible.builtin.file` |
| 2 | **Populate sources.txt** | Decodes each base64 URL variable, writes the manifest file using a heredoc, and sets ownership |
| 3 | **Deploy harvester script** | Copies the inline Python script to `/opt/raphael-tts/scripts/harvest_dataset.py` with `0755` mode |

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `pi4-worker-01` | Target host for deployment |
| `raphael_user` | `maynard` (from `ansible_user`) | File ownership |
| `raphael_dir` | `/opt/raphael-tts` | Root install directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset root |

### Data Flow Summary

```
sources.txt  ──▶  harvest_dataset.py  ──▶  raw/  ──▶  ffmpeg silence slice  ──▶  wavs/raphael_NNN.wav
                                                                              └──▶  .sliced_raw.log (done tracking)
```

The playbook runs with `become: true` (root escalation) to create directories under `/opt/`. The script itself is self-contained—no systemd unit, no cron job, and no network port. It is invoked manually or on-demand by the operator, making it a pure batch tool rather than a persistent service.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:52 AM EST.*
