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

1. **Parse sources** — Reads `sources.txt`, skipping comments and blank lines, splitting each line on `|` to extract the URL and its list of time ranges.
2. **Download & slice** — For each unprocessed segment, it downloads the audio via `yt-dlp` (invoked through `subprocess`), then uses `ffmpeg`'s silence detection to split the raw audio into individual utterance-level WAV clips.
3. **Track progress** — After slicing a raw segment, it appends an entry to `.sliced_raw.log` so that subsequent runs skip already-processed segments. This makes the pipeline **incremental**: you can re-run it safely after adding new sources.

The script uses `argparse` for CLI options and generates sequentially numbered output files matching the pattern `raphael_*.wav` in the `wavs/` directory. The `next_clip_index()` function scans existing WAV files to determine the next available index, ensuring no filename collisions.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

| Step | Ansible Task | What It Does |
|---|---|---|
| 1 | **Create dataset staging directories** | Creates `/opt/raphael-tts/dataset/`, `raw/`, and `wavs/` with a loop over `ansible.builtin.file` |
| 2 | **Populate sources.txt** | Decodes base64 URLs, writes the manifest via a heredoc shell block, then `chown`s it to `raphael_user` |
| 3 | **Deploy harvester script** | Uses `ansible.builtin.copy` to write `harvest_dataset.py` inline (content embedded in the playbook), sets `0755` |

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `pi4-worker-01` | Target host for the playbook |
| `raphael_user` | `maynard` (from `ansible_user`) | File ownership |
| `raphael_dir` | `/opt/raphael-tts` | Root install directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Dataset root |

### Data Flow

```
sources.txt ──► harvest_dataset.py ──► raw/ (intermediate audio)
                                            │
                                            ▼
                                     ffmpeg silence detection
                                            │
                                            ▼
                                       wavs/ (final clips)
                                            │
                                            ▼
                                   .sliced_raw.log (progress)
```

The script reads `sources.txt`, downloads raw audio into `raw/`, slices it into individual WAV files in `wavs/`, and logs completed segments in `.sliced_raw.log`. The resulting WAV clips are the training input for the **Raphael Piper TTS** voice model, which runs elsewhere in the homelab.

### No Systemd Unit or Network Port

Unlike other Raphael services (e.g., `raphael-mapper` on `orin-nano:8003`), the harvester is a **batch job**, not a persistent daemon. It has no systemd unit, no listening port, and no network exposure. It is invoked manually or via cron on the worker node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:51 PM EST.*
