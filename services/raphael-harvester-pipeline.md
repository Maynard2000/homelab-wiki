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

The harvester reads `sources.txt`, which maps each source video URL to one or more `MM:SS-MM:SS` time ranges. It downloads only the specified segments (not full videos), then runs ffmpeg's silence-detection filter to slice each segment into individual clips at natural pause boundaries. This produces a directory of short, speech-only audio files ready for curation.

The source URLs are stored base64-encoded in the Ansible playbook variables (`ep1_url_b64`, `ep2_url_b64`, `s1_full_url_b64`, `raphael_s2_clip_b64`) and decoded at deploy time, keeping them out of plaintext in the manifest.

### Curation Scripts (`orin-nano`)

The curation workspace on `orin-nano` handles the quality-control phase:

- **`curate_refs.py`** — the full curation pipeline that isolates the target voice, applies denoising, normalizes loudness, and runs STT (speech-to-text) transcription so each clip can be labeled and verified.
- **`filter_pure_sage.py`** — a regex-based filter that scans transcriptions and keeps only clips where the Great Sage character is speaking, discarding narration, other characters, or off-topic speech.

### Inspection Playbook (Control Node)

The `inspect-tts-env.yml` playbook uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` into `/tmp/orin-tts-inspect/` on the control node. This allows review and version comparison without SSH-ing into the host.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

The entire pipeline is deployed via the Ansible playbook `deploy_raphael_harvester.yml`, targeting `worker-01` (configurable via `target_worker` variable). The playbook:

1. **Creates directories** — `/opt/raphael-tts/` and `/opt/raphael-tts/dataset/` with ownership set to the `raphael_user` (defaults to `ansible_user` or `maynard`).
2. **Writes `sources.txt`** — generates the manifest inline using a heredoc, mapping each decoded URL to its curated time ranges.
3. **Deploys `harvest_dataset.py`** — the incremental batch harvester script is pushed to `/opt/raphael-tts/scripts/`.

### Data Flow

```
sources.txt (URLs + time ranges)
        │
        ▼
  harvest_dataset.py  ──►  raw clips in dataset_dir
        │
        ▼
  [transfer to orin-nano]
        │
        ▼
  curate_refs.py  ──►  denoised, normalized, transcribed clips
        │
        ▼
  filter_pure_sage.py  ──►  Great Sage–only clips (TTS-ready)
```

### Key Variables

| Variable | Default | Role |
|----------|---------|------|
| `target_worker` | `worker-01` | Target host for harvester deploy |
| `raphael_user` | `maynard` | File ownership on worker |
| `raphael_dir` | `/opt/raphael-tts` | Root working directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Raw clip staging area |
| `dataset_root` | `/opt/raphael-tts-dataset` | Curation workspace on orin-nano |

### Source Manifest Structure

The `sources.txt` file uses a pipe-delimited format:

- **Episode 1** — 5 time ranges across the episode
- **Season 2 clip** — single range (00:00:00–00:02:15)
- **Episode 2** — single range (00:01:30–00:08:30)
- **Season 1 full** — 5 time ranges spanning the full episode

Each range is comma-separated after the URL, enabling multiple non-contiguous segments per source.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal — training a Piper TTS voice model for the Great Sage character |
| **STT** | Speech-to-Text | Used in curation to transcribe clips so they can be filtered and labeled |
| **IaC** | Infrastructure as Code | The entire pipeline is defined in Ansible playbooks in `homelab-iac`, making deployments reproducible |
| **ffmpeg** | Free (software) for Moving Picture Experts Group | The audio processing tool used for silence detection and clip slicing |
| **MM:SS** | Minutes:Seconds | The timestamp format used in `sources.txt` to define exact segment boundaries |
| **heredoc** | Here Document | A shell/Ansible technique for writing multi-line file content inline within a task |
| **base64** | Base64 Encoding | URLs are base64-encoded in playbook variables to avoid plaintext exposure in manifests |
| **regex** | Regular Expression | Used by `filter_pure_sage.py` to pattern-match Great Sage dialogue in transcriptions |
| **denoising** | — | Removing background noise from audio clips to improve TTS training quality |
| **normalization** | Loudness Normalization | Ensuring all clips have consistent volume levels for uniform model training |
| **fetch** | `ansible.builtin.fetch` | An Ansible module that copies files from a remote host to the control node for inspection |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:22 AM EST.*
