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

The `sources.txt` manifest maps each source variable to one or more timestamp ranges. For example:

- `EP1_URL` → five ranges (e.g., `00:03:25–00:04:45`, `00:05:24–00:05:50`, etc.)
- `S2_CLIP` → one range (`00:00:00–00:02:15`)
- `EP2_URL` → one range (`00:01:30–00:08:30`)
- `S1_FULL` → five ranges spanning several hours of source material

The `harvest_dataset.py` script is deployed as an executable (`mode: 0755`) owned by the `raphael_user` (defaults to `maynard`). It uses `argparse` for CLI arguments, `subprocess` to invoke ffmpeg, and `pathlib` for filesystem operations.

### Curation Scripts (`orin-nano`)

On the Orin Nano, the curation layer takes raw clips and prepares them for TTS training:

- **`curate_refs.py`** runs the full curation pipeline: audio isolation, denoising, loudness normalization, and speech-to-text transcription.
- **`filter_pure_sage.py`** applies regex-based filtering to isolate dialogue lines spoken exclusively by the Great Sage character, discarding narration or other characters' lines.

### Inspection Playbook (Control Node)

`inspect-tts-env.yml` pulls scripts from `orin-nano` back to the control node for human review, ensuring the curation logic stays auditable without needing direct SSH into the Orin Nano.

---

## 3. How It Is Deployed and Wired Together

### Deployment Mechanism

Everything is driven by **Ansible playbooks** in the `homelab-iac` repository. The primary deployment playbook is:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

**Key playbook variables:**

| Variable | Value / Default |
|----------|----------------|
| `target_worker` | `pi4-worker-01` (default) |
| `raphael_user` | `maynard` (default) |
| `raphael_dir` | `/opt/raphael-tts` |
| `dataset_dir` | `/opt/raphael-tts/dataset` |

**Source URLs** are stored as base64-encoded strings in playbook vars (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`) and decoded at runtime. This avoids plaintext YouTube URLs in version control.

### Data Flow

1. **Playbook execution** → Ansible SSHes into `pi4-worker-01` with `become: true` (root privileges).
2. **Directory creation** → Staging directories are created under `/opt/raphael-tts/dataset/` with proper ownership.
3. **Manifest generation** → A `sources.txt` file is written via an `INNER_EOF` heredoc, mapping each source variable to its timestamp ranges. Ownership is set to `raphael_user`.
4. **Script deployment** → `harvest_dataset.py` is copied to `/opt/raphael-tts/scripts/` with executable permissions.
5. **Harvesting** → The script downloads audio via ffmpeg/yt-dlp, slices it according to `sources.txt`, and writes clips to the dataset directory.
6. **Curation** → Clips are transferred to `orin-nano` where `curate_refs.py` and `filter_pure_sage.py` process them into clean, labeled TTS training samples.

### No Persistent Services

The harvester is **not** a long-running daemon. It is a batch script invoked manually or via cron after playbook deployment. There are no systemd units, open ports, or network listeners associated with this pipeline—it is purely a file-based, script-driven workflow orchestrated through Ansible.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:03 AM EST.*
