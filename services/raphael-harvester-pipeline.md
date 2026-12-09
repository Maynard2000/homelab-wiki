# Raphael Harvester Pipeline – Data Collection and Curation Flow

## Overview

The Raphael Harvester Pipeline is an automated, multi-stage system for collecting, slicing, curating, and preparing audio samples of the "Great Sage" character voice for use as training data in a Piper TTS model. The pipeline spans two primary hosts in the homelab and is orchestrated entirely through Ansible playbooks stored in the `homelab-iac` repository.

---

## 1. What Is Installed and Configured

| Component | Host | Path | Purpose |
|---------|------|------|---------|
| Harvester & Slicer | `pi4-worker-01` | `/opt/raphael-tts/` | Downloads source audio, slices into clips |
| Dataset directory | `pi4-worker-01` | `/opt/raphael-tts/dataset/` | Stores harvested raw audio clips |
| Curation scripts | `orin-nano` | `/opt/raphael-tts-dataset/` | Isolation, denoising, normalization, STT |
| `curate_refs.py` | `orin-nano` | `/opt/raphael-tts-dataset/curate_refs.py` | Full curation pipeline |
| `filter_pure_sage.py` | `orin-nano` | `/opt/raphael-tts-dataset/filter_pure_sage.py` | Regex filter for Great Sage dialogue |
| Inspection playbook | Control node | `homelab-iac/inspect-tts-env.yml` | Fetches scripts from orin-nano for review |

---

## 2. What Each Service Does (Plain English)

### Harvester & Slicer (`pi4-worker-01`)

The `deploy_raphael_harvester.yml` playbook deploys a Python script (`harvest_dataset.py`) and supporting infrastructure to the Alpine-based Raspberry Pi worker. Its job:

- **Download** source audio from YouTube using base64-encoded URLs stored in playbook variables (decoded at runtime to avoid plaintext exposure).
- **Slice** the downloaded audio into silence-delimited clips using ffmpeg, targeting specific timestamp ranges defined in a `sources.txt` manifest.
- **Stage** the resulting clips into the dataset directory for downstream curation.

The slicing uses precise time-range definitions per source, such as:

- **EP1**: Multiple ranges (e.g., `00:03:25-00:04:45`, `00:09:40-00:11:45`)
- **S2 Clip**: `00:00:00-00:02:15`
- **EP2**: `00:01:30-00:08:30`
- **S1 Full**: Five ranges spanning `00:50:00` through `09:20:00`

### Curation Pipeline (`orin-nano`)

On the Orin Nano, the curation scripts take raw harvested clips and produce clean, labeled training samples:

- **`curate_refs.py`** runs the full pipeline: vocal isolation → denoising → normalization → speech-to-text transcription.
- **`filter_pure_sage.py`** applies regex-based content filtering to isolate only Great Sage dialogue lines, discarding narration or other characters.
- A dedicated Python virtual environment (`{{ curator_venv }}`) holds all audio/ML dependencies.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook: `deploy_raphael_harvester.yml`

| Setting | Value |
|---------|-------|
| Target host | `pi4-worker-01` (default) |
| Privilege escalation | `become: true` |
| User | `{{ raphael_user }}` (defaults to `maynard`) |
| Base directory | `/opt/raphael-tts` |
| Dataset directory | `/opt/raphael-tts/dataset` |

**Deployment flow:**

1. **Create staging directories** – The playbook loops over required paths, creating them with `0755` permissions owned by `raphael_user`.
2. **Write `sources.txt`** – A heredoc generates the timestamp manifest mapping each source variable to its slice ranges, then `chown`s it to the raphael user.
3. **Deploy `harvest_dataset.py`** – The main Python script is copied inline via `ansible.builtin.copy` with mode `0755`. It imports `argparse`, `re`, `subprocess`, and `pathlib`, reads from `DATASET_DIR`, and orchestrates ffmpeg slicing.

### Source URL Variables (Base64-Encoded)

| Variable | Decoded Target |
|----------|---------------|
| `ep1_url_b64` | `youtube.com/watch?v=aNJeqk_J6xY` |
| `raphael_s2_clip_b64` | `youtube.com/watch?v=UQCAR5IYYqs=` |
| `ep2_url_b64` | `youtube.com/watch?v=kjgpvdc20Ow=` |
| `s1_full_url_b64` | `youtube.com/watch?v=O5PE RIDGduY=` |

URLs are stored base64-encoded in the playbook's `vars` block and decoded at runtime by the harvester script before passing them to the download tool.

### Data Flow Summary

```
YouTube Sources
      │
      ▼ (base64 decode → download)
pi4-worker-01: /opt/raphael-tts/dataset/
      │
      │  ffmpeg silence-slicing per sources.txt ranges
      ▼
Raw audio clips (silence-delimited)
      │
      ▼ (transfer to orin-nano)
orin-nano: /opt/raphael-tts-dataset/
      │
      ├─ filter_pure_sage.py → Great Sage lines only
      ├─ curate_refs.py → isolate → denoise → normalize → STT
      ▼
Clean labeled training samples for Piper TTS
```

### Inspection & Review

The `inspect-tts-env.yml` playbook on the control node fetches the curation scripts from `orin-nano` for manual review, ensuring the pipeline code stays auditable without direct SSH access to the worker.

---

## Key Design Decisions

- **Base64 URL encoding** keeps source references out of plaintext logs and shell history.
- **Timestamp-range slicing** avoids manual editing—adding a new source only requires appending a line to `sources.txt`.
- **Two-host split** leverages the Pi's low power for bulk I/O (downloading/slicing) while the Orin Nano's GPU handles ML-intensive curation (isolation, denoising, STT).
- **Inline script deployment** via Ansible `copy` with heredoc content means no separate artifact repository is needed—the playbook is the single source of truth.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:51 AM EST.*
