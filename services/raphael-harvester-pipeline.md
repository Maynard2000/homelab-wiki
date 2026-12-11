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

The harvester reads `sources.txt`, which maps each source video URL to one or more `MM:SS-MM:SS` time ranges. It downloads only the specified segments (not full videos), then runs ffmpeg's silence detection to slice each segment into individual clips at natural pause boundaries. This produces short, speech-only audio fragments suitable for TTS training.

The process is **incremental**: it tracks what has already been harvested and skips clips it has already produced, so re-running the playbook doesn't duplicate work.

### Source Manifest (`sources.txt`)

The manifest is generated inline by the Ansible playbook using base64-encoded URLs (decoded at deploy time). Each line pairs a decoded URL with a comma-separated list of time ranges:

- **EP1** — five segments covering early dialogue
- **S2 Clip** — one segment from a short clip
- **EP2** — one longer segment
- **S1 Full** — six segments spread across a full episode

This structure lets you add new sources or adjust time ranges by editing the playbook variables and re-running.

### Curation Pipeline (`orin-nano`)

Once raw clips exist on `worker-01`, the curation scripts on `orin-nano` handle quality control:

- **`curate_refs.py`** — runs the full curation chain: audio isolation (removing background noise/music), denoising, loudness normalization, and speech-to-text transcription so each clip gets a text label.
- **`filter_pure_sage.py`** — applies regex patterns to the transcribed text to keep only lines that are clearly Great Sage dialogue, discarding narration, other characters, or ambiguous speech.

### Inspection Playbook (Control Node)

The `inspect-tts-env.yml` playbook uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` into `/tmp/orin-tts-inspect/` on the control node. This lets you review and diff the curation scripts without SSH-ing into the Orin Nano directly.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

1. **Ansible playbook** `deploy_raphael_harvester.yml` targets `worker-01` (configurable via `target_worker` variable, defaults to `worker-01`).
2. It creates the directory tree under `/opt/raphael-tts/` owned by the `raphael_user` (defaults to `ansible_user` or `maynard`).
3. It writes `sources.txt` with decoded URLs and time ranges.
4. It deploys `harvest_dataset.py` to `/opt/raphael-tts/scripts/`.
5. Running the script on `worker-01` begins incremental harvesting.

### Data Flow

```
sources.txt (URLs + time ranges)
        │
        ▼
  harvest_dataset.py  ──►  raw clips in /opt/raphael-tts/dataset/
        │
        ▼  (manual or scheduled transfer)
  orin-nano:/opt/raphael-tts-dataset/
        │
        ▼
  curate_refs.py  ──►  isolated, normalized, transcribed clips
        │
        ▼
  filter_pure_sage.py  ──►  Great Sage–only training set
        │
        ▼
  Piper TTS training data
```

### Key Ansible Variables

| Variable | Default | Role |
|----------|---------|------|
| `target_worker` | `worker-01` | Target host for harvester deploy |
| `raphael_user` | `maynard` | File ownership on worker |
| `raphael_dir` | `/opt/raphael-tts` | Root working directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Clip staging area |
| `dataset_root` | `/opt/raphael-tts-dataset` | Curation workspace on orin-nano |

### Playbook Inventory

| Playbook | Target | Action |
|----------|--------|--------|
| `deploy_raphael_harvester.yml` | `worker-01` | Deploy harvester + sources.txt |
| `inspect-tts-env.yml` | `orin-nano` | Fetch curation scripts for review |

### Recent Changes

Recent commits have focused on the broader Raphael ecosystem:

- **Harness refactoring** (`3b90bcc`): Extracted a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) for the agent harness.
- **Watchdog hardening** (`dac8ccd`): Added 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction.
- **RAG sync** (`aafa184`, `dfe0085`): OtterWiki included in `sync_rag`; deleted document paths now sent during incremental sync to Qdrant.
- **Prompt safety** (`f29edaa`): TOOL SAFETY INVARIANT synced with `harness_policy.MUTATING_TOOLS`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal — training a Piper TTS voice model for the Great Sage character |
| **STT** | Speech-to-Text | Used in curation to transcribe clips so `filter_pure_sage.py` can classify dialogue |
| **IaC** | Infrastructure as Code | All deployment is via Ansible playbooks in `homelab-iac`, no manual setup |
| **FFmpeg** | (proper name) | The audio processing tool used for silence detection and clip slicing |
| **MM:SS** | Minutes:Seconds | Time-range format used in `sources.txt` to specify exact segments to harvest |
| **RAG** | Retrieval-Augmented Generation | Related pipeline component; `sync_rag` keeps the vector store updated with curated knowledge |
| **KV-cache** | Key-Value Cache | Not directly used here, but relevant to the harness state machine that orchestrates agent tasks |
| **MoE** | Mixture of Experts |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:38 AM EST.*
