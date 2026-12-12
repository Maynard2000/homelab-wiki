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

The harvester reads `sources.txt`, which maps each source video URL to one or more `MM:SS-MM:SS` time ranges. It downloads only the specified segments (not full videos), then runs ffmpeg's silence-detection filter to slice each segment into individual utterance-length clips. This produces a clean set of short audio files ready for curation.

The source URLs are stored as base64-encoded variables in the Ansible playbook (`ep1_url_b64`, `ep2_url_b64`, `s1_full_url_b64`, `raphael_s2_clip_b64`) and decoded at deploy time into `sources.txt`. Each line pairs a URL with a comma-separated list of time ranges.

### Curation Scripts (`orin-nano`)

Once raw clips land on `worker-01`, the curation pipeline on `orin-nano` takes over:

- **`curate_refs.py`** — the full curation pipeline: isolates the voice track, applies denoising, normalizes loudness, and runs speech-to-text (STT) to generate reference transcripts.
- **`filter_pure_sage.py`** — a regex-based filter that scans STT transcripts and keeps only lines matching Great Sage dialogue patterns, discarding narration, other characters, or noise.

### Inspection Playbook (Control Node)

The `inspect-tts-env.yml` playbook uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` into `/tmp/orin-tts-inspect/` on the control node. This lets the operator review and version-control the curation logic without SSH-ing into the Orin Nano directly.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

1. **`deploy_raphael_harvester.yml`** runs against `worker-01` (default target, overridable via `target_worker` variable). It:
   - Creates the dataset staging directories under `/opt/raphael-tts/dataset/` owned by the `raphael_user` (defaults to `ansible_user` or `maynard`).
   - Writes `sources.txt` with decoded URLs and their time-range manifests.
   - Deploys `harvest_dataset.py` as the incremental batch harvester and ffmpeg silence-slicer.

2. **Curation scripts** are deployed to `orin-nano` under `/opt/raphael-tts-dataset/` (managed separately, source files live in `files/curate_refs.py` within the repo).

3. **`inspect-tts-env.yml`** fetches the curation scripts back to the control node for review whenever changes are made.

### Data Flow

- **Source → Raw Clips:** `sources.txt` URLs + time ranges → `harvest_dataset.py` downloads segments → ffmpeg silence-slices into individual clips in `dataset_dir`.
- **Raw Clips → Curated Clips:** Clips are transferred to `orin-nano` → `curate_refs.py` denoises, normalizes, and transcribes → `filter_pure_sage.py` keeps only Great Sage lines.
- **Curated Clips → RAG Sync:** Per recent commits (`aafa184`, `dfe0085`), curated outputs feed into `sync_rag` and Qdrant vector store synchronization on every commit, keeping the knowledge base current.

### Key Variables

| Variable | Default | Role |
|----------|---------|------|
| `target_worker` | `worker-01` | Ansible host target |
| `raphael_user` | `maynard` | File ownership |
| `raphael_dir` | `/opt/raphael-tts` | Root working dir |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Clip staging |
| `dataset_root` | `/opt/raphael-tts-dataset` | Curation workspace |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | The end goal — training a Piper TTS voice model for the Great Sage character |
| STT | Speech-to-Text | Used in curation to transcribe clips so dialogue can be filtered |
| IaC | Infrastructure as Code | The entire pipeline is declaratively managed via Ansible playbooks in `homelab-iac` |
| RAG | Retrieval-Augmented Generation | Curated data syncs into a RAG pipeline (Qdrant) for knowledge retrieval |
| ffmpeg | Free (cross-platform) multimedia framework | Performs the silence-detection slicing that turns long segments into individual clips |
| MM:SS | Minutes:Seconds | Timestamp format used in `sources.txt` to define exact audio ranges |
| KV-cache | Key-Value Cache | Relevant to the broader homelab LLM inference stack that consumes RAG data |
| OOM | Out of Memory | A runtime failure mode to watch for when processing large audio batches |
| TTL | Time to Live | Applies to cached/staged data lifecycle management across hosts |
| Qdrant | (proper noun) Vector database | Stores embeddings of curated content for semantic search in the RAG pipeline |
| Piper | (proper noun) Neural TTS engine | The target model architecture for the Great Sage voice |
| Ansible | (proper noun) Automation tool | Orchestrates deployment, file management, and cross-host fetch operations |
| base64 | Binary-to-text encoding | Source URLs are base64-encoded in playbooks to avoid plaintext exposure |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:10 AM EST.*
