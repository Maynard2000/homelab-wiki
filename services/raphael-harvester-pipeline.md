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

The harvester reads `sources.txt`, which maps each source video URL to one or more `MM:SS-MM:SS` time ranges. It downloads only the specified segments (not full videos), then runs ffmpeg's silence detection to slice each segment into individual utterance-length clips. This produces a clean set of short audio files ready for curation.

The source URLs are stored as base64-encoded variables in the Ansible playbook (`ep1_url_b64`, `ep2_url_b64`, `s1_full_url_b64`, `raphael_s2_clip_b64`) and decoded at deploy time into `sources.txt`. Each entry pairs a URL with a comma-separated list of time ranges, for example:

```
${EP1_URL} | 00:03:25-00:04:45,00:05:24-00:05:50,00:09:40-00:11:45,...
```

The script is **incremental** — it tracks what it has already harvested and skips duplicates on re-runs, making it safe to add new sources without re-downloading everything.

### Curation Scripts (`orin-nano`)

Once raw clips exist, the curation pipeline on `orin-nano` performs quality filtering:

- **`curate_refs.py`** — the full curation pipeline that isolates the target voice, denoises, normalizes loudness, and runs STT (speech-to-text) to generate reference transcripts.
- **`filter_pure_sage.py`** — a regex-based filter that keeps only lines of dialogue attributable to the Great Sage character, discarding narration or other speakers.

### Inspection Playbook (Control Node)

The `inspect-tts-env.yml` playbook uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` down to `/tmp/orin-tts-inspect/` on the control node. This lets you review the curation logic without SSH-ing into the Orin Nano directly.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

1. **Playbook execution** — `deploy_raphael_harvester.yml` targets `worker-01` (configurable via `target_worker` variable), runs with `become: true` for root privileges, and creates the directory structure under `/opt/raphael-tts/`.

2. **Variable injection** — Source URLs are base64-encoded in the playbook vars and decoded into `sources.txt` via a heredoc (`INNER_EOF`). The file is then `chown`'d to the `raphael_user` (defaults to `ansible_user` or `maynard`).

3. **Script deployment** — The `harvest_dataset.py` script is pushed to `worker-01` and made executable. It handles both the download phase (segment extraction) and the slicing phase (ffmpeg silence detection).

4. **Curation on `orin-nano`** — The curation scripts are deployed separately to `/opt/raphael-tts-dataset/` on the Orin Nano, which has the GPU/CPU headroom for heavier audio processing (denoising, STT inference).

### Data Flow Summary

```
sources.txt (URLs + time ranges)
    │
    ▼
harvest_dataset.py on worker-01
    │  downloads segments → ffmpeg silence-slicer
    ▼
/opt/raphael-tts/dataset/  (raw clips)
    │
    ▼  [manual or scheduled transfer]
orin-nano: /opt/raphael-tts-dataset/
    │  curate_refs.py → filter_pure_sage.py
    ▼
Curated, labeled audio clips → Piper TTS training
```

### Key Ansible Variables

| Variable | Default | Role |
|----------|---------|------|
| `target_worker` | `worker-01` | Which node runs the harvester |
| `raphael_user` | `maynard` | File ownership on worker |
| `raphael_dir` | `/opt/raphael-tts` | Root working directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Clip staging area |
| `dataset_root` | `/opt/raphael-tts-dataset` | Curation workspace on orin-nano |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal — training a Piper TTS voice model for the Great Sage character |
| **STT** | Speech-to-Text | Used in curation to generate reference transcripts from audio clips |
| **IaC** | Infrastructure as Code | The entire pipeline is defined in Ansible playbooks in `homelab-iac`, making it reproducible |
| **ffmpeg** | Free (formerly Fast) Media Manager | The audio tool that detects silence boundaries and slices long segments into individual clips |
| **MM:SS** | Minutes:Seconds | The timestamp format used in `sources.txt` to mark exact time ranges within source videos |
| **RAG** | Retrieval-Augmented Generation | Related homelab pipeline (sync_rag/Qdrant) that ingests curated content for knowledge retrieval |
| **KV-cache** | Key-Value Cache | Inference optimization relevant to TTS model serving once trained |
| **OOM** | Out of Memory | A risk during heavy audio processing — why curation runs on `orin-nano` (more RAM) rather than the worker |
| **TTL** | Time to Live | Relevant when scheduling incremental harvest runs to avoid stale re-downloads |
| **Piper** | Piper TTS | The lightweight neural TTS engine that will consume the curated dataset for voice synthesis |
| **base64** | Binary-to-text encoding | Used to obfuscate source URLs in the playbook while keeping them decodable at deploy time |
| **heredoc** | Here-document | Shell syntax (`INNER_EOF`) used in the Ansible task to write multi-line content to `sources.txt` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:25 AM EST.*
