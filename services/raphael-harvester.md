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

A simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook generates this file from base64-encoded URL variables (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`), decoding them at deploy time via `base64 -d`.

The current manifest covers four source videos from the "English Dub Great Sage / Raphael" series:

- **EP1** — five segments (e.g., `00:03:25-00:04:45`, `00:09:40-00:11:45`, etc.)
- **S2 Clip** — one segment (`00:00:00-00:02:15`)
- **EP2** — one segment (`00:01:30-00:08:30`)
- **S1 Full** — five segments spanning hours (e.g., `00:50:00-00:56:00`, `09:08:00-09:20:00`)

### `harvest_dataset.py` — The Harvester Script

A Python 3 script that performs three jobs in sequence:

1. **Parse** — Reads `sources.txt`, splits each line on `|` to extract the URL and its time ranges. Skips comments and blank lines.
2. **Download** — Pulls the specified time segments from YouTube (via `yt-dlp` or `ffmpeg` subprocess calls) into `/opt/raphael-tts/dataset/raw/`.
3. **Slice** — Uses `ffmpeg` silence detection to chop each raw audio file into individual WAV clips, writing them to `/opt/raphael-tts/dataset/wavs/` with sequential names like `raphael_0001.wav`, `raphael_0002.wav`, etc.

The script is **incremental**: it maintains a done log (`.sliced_raw.log`) and a `next_clip_index()` function that scans existing WAV files to determine the next sequential number, so re-runs never overwrite or duplicate clips.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is deployed via a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

**Target:** `worker-01` (configurable via `target_worker` variable).

**Task sequence:**

1. **Create directories** — `ansible.builtin.file` loop creates `dataset/`, `dataset/raw/`, and `dataset/wavs/` with correct ownership and `0755` mode.
2. **Populate `sources.txt`** — `ansible.builtin.shell` decodes four base64 URL variables, writes the manifest via a heredoc, and sets ownership.
3. **Deploy `harvest_dataset.py`** — `ansible.builtin.copy` writes the full Python script inline to `/opt/raphael-tts/scripts/`, mode `0755`.

### Key Variables

| Variable | Default | Role |
|---|---|---|
| `target_worker` | `worker-01` | Ansible host target |
| `raphael_user` | `maynard` | File ownership |
| `raphael_dir` | `/opt/raphael-tts` | Root install path |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Data staging root |

### Data Flow

```
sources.txt → harvest_dataset.py → raw/ → ffmpeg slice → wavs/
                                                        ↓
                                              Piper TTS training
```

The output WAVs in `/opt/raphael-tts/dataset/wavs/` are the final product—clean, individually-named audio clips ready to feed into the Piper TTS training pipeline. No systemd unit or cron job is defined in the playbook; the harvester is run manually or on-demand after deployment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal—these WAV clips train a voice model that can speak as "Raphael." |
| **IaC** | Infrastructure as Code | The entire harvester is defined in an Ansible playbook, making it reproducible and version-controlled. |
| **WAV** | Waveform Audio File Format | The output format for TTS training clips—uncompressed, high-quality audio. |
| **URL** | Uniform Resource Locator | Each source video is identified by its YouTube URL in the manifest. |
| **YML** | YAML (YAML Ain't Markup Language) | The file format of the Ansible playbook (`.yml` extension). |
| **B64** | Base64 Encoding | Source URLs are stored base64-encoded in playbook variables to avoid plaintext exposure in the repo. |
| **Piper** | Piper TTS | The open-source neural TTS engine that will consume these WAV clips for voice model training. |
| **Silence Detection** | — | An `ffmpeg` feature that finds pauses in audio, used to automatically split continuous recordings into individual utterances. |
| **Incremental** | — | The script tracks what's already been processed (via `.sliced_raw.log` and file scanning), so it can be safely re-run without duplicating work. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:56 AM EST.*
