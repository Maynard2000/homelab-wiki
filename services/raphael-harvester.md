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

A simple text file where each line pairs a YouTube URL with one or more comma-separated time ranges in `HH:MM:SS-HH:MM:SS` format. It tells the harvester exactly which parts of which videos to extract. The playbook generates this file from base64-encoded URL variables (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`), decoding them at deploy time and writing the expanded manifest via a heredoc.

### `harvest_dataset.py` — The Harvester Script

A self-contained Python 3 script that performs three jobs in sequence:

1. **Parse** — Reads `sources.txt`, skipping comments and blank lines, splitting each line on `|` to extract the URL and its time-range list.
2. **Download** — Invokes `yt-dlp` (via `subprocess`) to pull each specified segment into `/opt/raphael-tts/dataset/raw/`.
3. **Slice** — Uses `ffmpeg` silence detection to chop each raw file into individual WAV clips, writing them to `/opt/raphael-tts/dataset/wavs/` with sequential names like `raphael_001.wav`, `raphael_002.wav`, etc.

The script is **incremental**: it checks `.sliced_raw.log` to skip raw files that have already been processed, and it computes the next clip index by scanning existing `raphael_*.wav` filenames so it never overwrites prior output.

### `.sliced_raw.log` — The Idempotency Guard

A simple log file listing raw audio files that have already been sliced. This makes the pipeline safe to re-run: if the playbook is applied again or the script is invoked manually, already-processed segments are skipped.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The entire service is deployed via a single Ansible playbook:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

**Target host:** `worker-01` (configurable via `target_worker` variable).

**Execution order:**

1. **Create directories** — `ansible.builtin.file` loop creates `dataset/`, `dataset/raw/`, and `dataset/wavs/` with correct ownership and `0755` mode.
2. **Populate `sources.txt`** — `ansible.builtin.shell` task decodes four base64-encoded YouTube URLs, then writes the manifest using a heredoc with pipe-delimited time ranges.
3. **Deploy `harvest_dataset.py`** — `ansible.builtin.copy` writes the full Python script inline (no external file dependency), setting `0755` executable permissions.

### Key Variables

| Variable | Default / Value |
|---|---|
| `target_worker` | `worker-01` |
| `raphael_user` | `maynard` (from `ansible_user`) |
| `raphael_dir` | `/opt/raphael-tts` |
| `dataset_dir` | `/opt/raphael-tts/dataset` |

### Data Flow

```
sources.txt  ──▶  harvest_dataset.py  ──▶  raw/  ──▶  wavs/
     │                    │                              │
  (URLs +          (yt-dlp download            (ffmpeg silence
  time ranges)      + ffmpeg slicing)           detection)
```

- **No systemd unit** is defined—the script is run manually or on-demand after playbook deployment.
- **No network ports** are opened; this is a purely batch, offline pipeline.
- **No database or API** is involved; all state is tracked via the filesystem (`.sliced_raw.log`).

### Source Segments Configured

The playbook currently maps four YouTube sources with specific time ranges:

- **EP1** — 5 segments (e.g., `00:03:25-00:04:45`, `00:09:40-00:11:45`, etc.)
- **S2 Clip** — 1 segment (`00:00:00-00:02:15`)
- **EP2** — 1 segment (`00:01:30-00:08:30`)
- **S1 Full** — 5 segments (e.g., `00:50:00-00:56:00`, `05:14:00-05:22:00`, etc.)

These are the "English Dub Great Sage / Raphael" segments used to build the voice training corpus.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal of this pipeline—producing WAV clips to train the Raphael voice model |
| **IaC** | Infrastructure as Code | The entire harvester is defined in an Ansible playbook, making it reproducible and version-controlled |
| **WAV** | Waveform Audio File Format | The output format for TTS training clips; uncompressed and universally supported by ML audio toolkits |
| **URL** | Uniform Resource Locator | Each source video is identified by its YouTube URL in the manifest |
| **API** | Application Programming Interface | Not used here—this pipeline is filesystem-only, which simplifies deployment |
| **SSH** | Secure Shell | Ansible connects to `worker-01` over SSH to execute the playbook tasks |
| **YAML** | YAML Ain't Markup Language | The format of the Ansible playbook and its variable definitions |
| **Heredoc** | Here-Document | A shell technique used in the playbook to write multi-line content (the sources manifest) in a single task |
| **Base64** | Base64 Encoding | YouTube URLs are stored base64-encoded in playbook variables to avoid special-character escaping issues in YAML |
| **Idempotent** | — | The script's use of `.sliced_raw.log` ensures re-running it doesn't duplicate work—a core IaC principle |
| **`ffmpeg`** | Fast Forward MPEG | The external tool used for silence detection and audio slicing; invoked via `subprocess` |
| **`yt-dlp`** | YouTube Download Program (fork)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:24 AM EST.*
