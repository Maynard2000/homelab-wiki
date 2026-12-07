# Raphael Harvester Pipeline – Data Collection and Curation Flow

## Overview

The Raphael Harvester Pipeline is an automated, multi-stage system for collecting, isolating, curating, and preparing audio samples of the "Great Sage" character voice for use as training data in a Piper TTS (text-to-speech) model. The pipeline spans multiple hosts in the homelab and is orchestrated entirely through Ansible playbooks stored in the `homelab-iac` repository.

---

## 1. What Is Installed and Configured

| Component | Host | Path | Purpose |
|-----------|------|------|---------|
| Harvester & Slicer | `pi4-worker-01` (Alpine) | `/opt/raphael-tts/` | Downloads source audio and slices it into silence-delimited clips |
| Dataset directory | `pi4-worker-01` | `/opt/raphael-tts/dataset/` | Stores harvested raw audio clips |
| Curation scripts | `orin-nano` | `/opt/raphael-tts-dataset/` | Vocal isolation, denoising, normalization, transcription |
| `curate_refs.py` | `orin-nano` | `/opt/raphael-tts-dataset/curate_refs.py` | Full curation pipeline (isolation → denoise → normalize → STT) |
| `filter_pure_sage.py` | `orin-nano` | `/opt/raphael-tts-dataset/filter_pure_sage.py` | Regex-based content filter to isolate Great Sage dialogue |
| Curator venv | `orin-nano` | `{{ curator_venv }}` | Python virtual environment with audio/ML dependencies |
| Inspection playbook | Control node | `homelab-iac/inspect-tts-env.yml` | Fetches scripts from orin-nano for review |

---

## 2. What Each Service/Component Does

### Harvester & Slicer (`deploy_raphael_harvester.yml`)

This playbook deploys a batch audio harvester to the Alpine-based Raspberry Pi 4 worker. It:

- **Downloads** source audio from YouTube URLs (stored as base64-encoded strings in playbook variables)
- **Silence-slices** the downloaded audio into individual clips suitable for TTS training
- Configures slicing parameters via CLI arguments:
  - `--noise-db` (default `-26.0`): Threshold in dB for detecting silence vs. speech
  - `--min-silence` (default `0.30`): Minimum silence duration in seconds to trigger a cut
  - `--min-len` (default `1.8`): Minimum clip length in seconds (discards shorter fragments)
  - `--max-len` (default `11.0`): Maximum clip length in seconds (splits longer segments)

The source URLs are decoded from base64 at runtime and point to specific YouTube videos containing Great Sage dialogue episodes. The playbook targets `pi4-worker-01` by default (overridable via `target_worker`), runs with `become: true`, and uses the `maynard` user by default.

**Source URLs configured in the playbook:**

| Variable | Base64-encoded YouTube URL |
|----------|---------------------------|
| `ep1_url_b64` | `aHR0cHM6Ly93d3cueW91dHViZS5jb20vd2F0Y2g/dj1hTkplcWtfSjZ4WQ==` |
| `raphael_s2_clip_b64` | `aHR0cHM6Ly93d3cueW91dHViZS5jb20vd2F0Y2g/dj1VUUNBUjVJWVlxcz0=` |
| `ep2_url_b64` | `aHR0cHM6Ly93d3cueW91dHViZS5jb20vd2F0Y2g/dj1ramdwdmRjMjBPdz0=` |
| `s1_full_url_b64` | `aHR0cHM6Ly93d3cueW91dHViZS5jb20vd2F0Y2g/dj1PNVBFUklER2R1WT0=` |

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook runs on `orin-nano` and performs the heavy-lift audio processing:

1. **Deploys** `curate_refs.py` to `{{ dataset_root }}` with mode `0755`, owned by `maynard`
2. **Executes** the script via the curator virtual environment (`{{ curator_venv }}/bin/python3`)
3. **Displays** the top 5 curated Great Sage reference clips from stdout

The curation script performs vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription in a single pass.

### Content Filter (`filter_pure_sage.py`)

This script operates on three directories on `orin-nano`:

| Directory | Path | Role |
|-----------|------|------|
| Raw | `/opt/raphael-tts-dataset/raw` | Input clips from harvester |
| Isolated | `/opt/raphael-tts-dataset/isolated` | Post vocal-isolation clips |
| Pure Sage | `/opt/raphael-tts-dataset/pure_sage` | Final output — only Great Sage dialogue |

It uses two regex patterns to classify speech:

- **`SAGE_START_RE`** — matches lines beginning with Great Sage's characteristic phrases: *"notice", "answer", "confirmed", "understood", "report", "warning", "affirmative", "negative", "request confirmed", "acquisition", "analysis", "announcement", "unique skill", "extra skill", "skills", "attained", "creating", "deletion of data", "receiving thought", "judging from", "signs of life", "the magic of", "the energy has", "it appears"*
- **`RIMURU_NOISE_RE`** — rejects clips containing Rimuru's casual speech patterns: *"i'm", "i've", "gonna", "wanna", "heck", "crap", "dude", "yeah", "hey", "whoa", "oh no", "can't", "don't", "awesome", "freaking", "slime", "baldi", "p-ha", "shabam", "uh-huh", "huh"*

The script uses `numpy`, `wave`, `subprocess`, and `shutil` for audio manipulation and transcription.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that targets `orin-nano`, fetches `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` on the control node, and flattens the directory structure for easy review.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                    │
│                                                                     │
│  deploy_raphael_harvester.yml ──► pi4-worker-01 (Alpine)           │
│  curate-raphael-refs.yml ──────► orin-nano                         │
│  inspect-tts-env.yml ──────────► orin-nano (fetch only)            │
└─────────────────────────────────────────────────────────────────────┘
```

### Data Flow

1. **Harvest** — `deploy_raphael_harvester.yml` pushes the harvester script to `pi4-worker-01:/opt/raphael-tts/`. The script decodes base64 YouTube URLs, downloads audio, and silence-slices it into clips stored in `/opt/raphael-tts/dataset/`.

2. **Transfer** — Raw clips are moved to `orin-nano:/opt/raphael-tts-dataset/raw/` for processing (the Pi 4 lacks the compute for vocal isolation).

3. **Curate** — `curate-raphael-refs.yml` runs `curate_refs.py` on `orin-nano` via the curator venv. This performs vocal stem isolation, denoising, normalization to 32 kHz, and STT transcription. Output lands in `/opt/raphael-tts-dataset/isolated/`.

4. **Filter** — `filter_pure_sage.py` reads isolated clips, transcribes them, applies the two regex filters, and copies only Great Sage dialogue into `/opt/raphael-tts-dataset/pure_sage/`. These are the final Piper TTS training references.

5. **Inspect** — `inspect-tts-env.yml` pulls the scripts back to the control node for code review without modifying the remote state.

### Key Configuration Details

| Setting | Value |
|---------|-------|
| Harvester target host | `pi4-worker-01` (default, overridable) |
| Curation host | `orin-nano` |
| Privilege escalation | `become: true` on harvester; `become: false` on curation execution |
| User/ownership | `maynard` on both hosts |
| Audio normalization target | 32 kHz |
| Silence detection threshold | −26.0 dB |
| Minimum clip length | 1.8 s |
| Maximum clip length | 11.0 s |
| Minimum silence gap for cut | 0.30 s |

The pipeline is entirely playbook-driven — no cron jobs or systemd timers are referenced in the available configuration. Each stage is invoked manually or via scheduled Ansible runs from the control node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:03 PM EST.*
