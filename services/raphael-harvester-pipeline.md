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

The harvester reads `sources.txt`, which maps each source video URL to one or more `MM:SS-MM:SS` time ranges. It downloads only the specified segments (not full videos), then runs ffmpeg's silence-detection filter to slice each segment into individual utterance-length clips. The result is a directory of short WAV files, each containing a single spoken phrase from the Great Sage character.

The `sources.txt` manifest is generated inline by the Ansible playbook using base64-encoded URLs (decoded at deploy time) paired with hand-curated time ranges. This means the manifest is version-controlled and reproducible—no manual downloading.

### Curation Scripts (`orin-nano`)

The curation workspace on `orin-nano` handles the post-harvest quality pass:

- **`curate_refs.py`** — runs isolation (voice activity detection), denoising, loudness normalization, and speech-to-text transcription to label each clip.
- **`filter_pure_sage.py`** — applies regex rules to the transcribed text to keep only clips where the Great Sage is speaking in-character (no narration, no other characters).

### Inspection Playbook (Control Node)

The `inspect-tts-env.yml` playbook uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` into `/tmp/orin-tts-inspect/` on the control node. This allows review and diff-checking of curation logic without SSH-ing into the node.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

1. **Playbook execution:** `deploy_raphael_harvester.yml` targets `worker-01` (configurable via `target_worker` variable) with `become: true` for root-level directory creation.
2. **Directory scaffolding:** The playbook creates `/opt/raphael-tts/` and `/opt/raphael-tts/dataset/` owned by the `raphael_user` (defaults to `ansible_user` or `maynard`).
3. **Manifest generation:** Source URLs (stored as base64 vars like `ep1_url_b64`, `s2_clip_b64`) are decoded and written into `sources.txt` with their associated time ranges via an `INNER_EOF` heredoc block.
4. **Script deployment:** `harvest_dataset.py` is pushed to `/opt/raphael-tts/scripts/` and made executable.

### Data Flow

```
sources.txt (manifest)
    │
    ▼
harvest_dataset.py ──► downloads segments ──► ffmpeg silence-slicer
    │                                              │
    ▼                                              ▼
/opt/raphael-tts/dataset/  ◄── raw WAV clips ────┘
    │
    ▼  (manual or scheduled transfer to orin-nano)
/opt/raphael-tts-dataset/
    │
    ▼
curate_refs.py ──► filter_pure_sage.py ──► final training set
```

### Key Variables

| Variable | Default | Role |
|----------|---------|------|
| `target_worker` | `worker-01` | Ansible host selector |
| `raphael_user` | `maynard` | File ownership |
| `raphael_dir` | `/opt/raphael-tts` | Root path |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Clip staging |
| `dataset_root` | `/opt/raphael-tts-dataset` | Curation workspace |

### Source Manifest Structure

Each line in `sources.txt` follows the format:

```
<URL> | <MM:SS-MM:SS>,<MM:SS-MM:SS>,...
```

Multiple time ranges per URL are comma-separated. The harvester processes each range independently, downloading only that segment via yt-dlp (or equivalent) before slicing.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal—training a Piper TTS voice model using curated clips |
| **STT** | Speech-to-Text | Used in curation to transcribe clips so `filter_pure_sage.py` can verify dialogue |
| **IaC** | Infrastructure as Code | Entire pipeline is deployed via Ansible playbooks in `homelab-iac` |
| **WAV** | Waveform Audio File Format | Uncompressed audio format used for harvested clips (ideal for ML training) |
| **VAD** | Voice Activity Detection | Isolation step in `curate_refs.py` that separates speech from silence/noise |
| **MM:SS** | Minutes:Seconds | Time-range notation used in `sources.txt` to specify exact clip boundaries |
| **b64** | Base64 Encoding | Source URLs stored as base64 in playbook vars to avoid plaintext in YAML |
| **ffmpeg** | Fast Forward Mpeg (audio/video) | The tool that performs silence detection and audio slicing |
| **regex** | Regular Expression | Pattern-matching used by `filter_pure_sage.py` to identify in-character dialogue |
| **heredoc** | Here-Document | Shell technique used in Ansible tasks to write multi-line file content inline |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:55 AM EST.*
