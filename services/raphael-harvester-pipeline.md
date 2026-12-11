# Raphael Harvester Pipeline – Data Collection and Curation Flow

## Overview

The Raphael Harvester Pipeline is an automated, multi-stage system for collecting, slicing, curating, and preparing audio samples of the "Great Sage" character voice for use as training data in a Piper TTS model. The pipeline spans two primary hosts in the homelab and is orchestrated entirely through Ansible playbooks stored in the `homelab-iac` repository.

---

## 1. What Is Installed and Configured

| Component | Host | Purpose |
|---------|------|---------|
| Harvester & Slicer | `worker-01` | Downloads source audio, slices into clips |
| Dataset directory | `worker-01` | Stores harvested raw audio clips |
| Curation scripts | `orin-nano` | Isolation, denoising, normalization, STT |
| Inspection playbook | Control node | Fetches scripts from orin-nano for review |

> **Note:** The worker node was renamed from `pi4-worker-01` to `worker-01` (commit `da25942`). All inventory references, telemetry metadata, and triage configs now use the new name.

**Key paths on `worker-01`:**

- `/opt/raphael-tts/` — root working directory (`raphael_dir`)
- `/opt/raphael-tts/dataset/` — staging area for raw audio clips (`dataset_dir`)
- `/opt/raphael-tts/dataset/sources.txt` — manifest of source URLs and MM:SS time ranges
- `/opt/raphael-tts/scripts/harvest_dataset.py` — incremental batch harvester and ffmpeg silence-slicer script

**Key paths on `orin-nano`:**

- `/opt/raphael-tts-dataset/` — curation workspace (`dataset_root`)
- `/opt/raphael-tts-dataset/curate_refs.py` — full curation pipeline (deployed from `files/curate_refs.py`)
- `/opt/raphael-tts-dataset/filter_pure_sage.py` — regex filter for Great Sage dialogue

---

## 2. What Each Service Does (Plain English)

### Harvester & Slicer (`worker-01`)

The harvester is a Python script (`harvest_dataset.py`) that performs two jobs in sequence:

1. **Download** — It reads `sources.txt`, which maps each source URL to one or more `MM:SS-MM:SS` time ranges. It uses `yt-dlp` (or equivalent) to pull only the specified segments rather than full episodes, keeping bandwidth and storage lean.
2. **Slice** — It runs `ffmpeg` with a silence-detection filter to chop each downloaded segment into individual clips at natural pause boundaries. Each clip becomes a discrete training sample.

The script is **incremental**: it tracks what it has already harvested and skips duplicates on re-runs, so you can add new entries to `sources.txt` without re-downloading everything.

### Curation Pipeline (`orin-nano`)

Once raw clips land on `worker-01`, they are copied (or synced) to `orin-nano` for quality curation:

- **`curate_refs.py`** — The main curation script. It applies a chain of audio-processing steps: voice activity detection to isolate speech, denoising, loudness normalization, and STT (speech-to-text) transcription so each clip can be labeled and verified.
- **`filter_pure_sage.py`** — A companion regex-based filter that scans transcriptions and keeps only lines where the Great Sage character is speaking, discarding narrator or other-character dialogue.

### Inspection Playbook (Control Node)

The `inspect-tts-env.yml` playbook runs from the Ansible control node and uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` into `/tmp/orin-tts-inspect/` locally. This lets you review and diff the curation scripts without SSH-ing into the Orin Nano.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

Everything is driven by two Ansible playbooks in `homelab-iac`:

| Playbook | Target Host | What It Does |
|----------|------------|--------------|
| `deploy_raphael_harvester.yml` | `worker-01` | Creates dirs, writes `sources.txt`, deploys harvester script |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts to control node for review |

**`deploy_raphael_harvester.yml`** runs with `become: true` (root privileges) and targets `worker-01` by default (overridable via `target_worker` variable). It:

1. Creates `/opt/raphael-tts/` and `/opt/raphael-tts/dataset/` with `0755` permissions owned by the `raphael_user` (defaults to `ansible_user`, typically `maynard`).
2. Writes `sources.txt` using a heredoc (`INNER_EOF`), populating it with base64-decoded URLs and their associated time ranges.
3. Deploys `harvest_dataset.py` to the scripts directory.

**Source URLs** are stored as base64-encoded strings in the playbook variables (`ep1_url_b64`, `s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`), decoded at runtime. This keeps raw URLs out of plain-text grep in the repo while still being fully reproducible.

### Data Flow

```
sources.txt (URLs + time ranges)
        │
        ▼
  harvest_dataset.py  ──yt-dlp──▶  raw segments
        │
        ▼
  ffmpeg silence-slicer  ──▶  individual clips in dataset/
        │
        ▼  (copy/sync to orin-nano)
  curate_refs.py  ──▶  denoised, normalized, transcribed clips
        │
        ▼
  filter_pure_sage.py  ──▶  Great Sage-only clips ready for Piper TTS training
```

### Key Variables

| Variable | Default | Meaning |
|----------|---------|---------|
| `raphael_user` | `maynard` | File ownership on worker |
| `raphael_dir` | `/opt/raphael-tts` | Root working directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Clip staging area |
| `dataset_root` | `/opt/raphael-tts-dataset` | Curation workspace on orin-nano |
| `target_worker` | `worker-01` | Ansible host override |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal — Piper TTS model trained on curated clips |
| **STT** | Speech-to-Text | Used in curation to transcribe clips and filter by character |
| **IaC** | Infrastructure as Code | All deployment is via Ansible playbooks in `homelab-iac` |
| **VAD** | Voice Activity Detection | Step in `curate_refs.py` that isolates speech from silence |
| **MM:SS** | Minutes:Seconds | Time-range format used in `sources.txt` to mark clip boundaries |
| **b64** | Base64 Encoding | Source URLs are stored base64-encoded in playbook vars |
| **SSH** | Secure Shell | Protocol used by Ansible to reach remote hosts |
| **Dir** | Directory | Filesystem folder for staging data |
| **Vars** | Variables | Playbook-level configurable values (paths, users, URLs) |
| **Heredoc** | Here-Document | Shell syntax used in Ansible tasks to write multi-line files |
| **Regex** | Regular Expression | Pattern-matching used in `filter_pure_sage.py` to identify Great Sage dialogue |
| **Diff** | Difference | Comparing file versions — the

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:54 AM EST.*
