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

The harvester reads `sources.txt`, which maps each source video URL to one or more `MM:SS-MM:SS` time ranges. It downloads only the specified segments (not full videos), then runs ffmpeg's silence detection to slice each segment into individual clips at natural pause boundaries. This produces a directory of short, speech-only audio files ready for curation.

The `sources.txt` manifest is generated inline by the Ansible playbook using base64-encoded URLs (decoded at deploy time) paired with hand-curated time ranges. Example entries from the playbook:

- **EP1** — multiple ranges across the episode (e.g., `00:03:25-00:04:45`, `00:09:40-00:11:45`)
- **S2 Clip** — a single short clip (`00:00:00-00:02:15`)
- **EP2** — one long range (`00:01:30-00:08:30`)
- **S1 Full** — five ranges spanning a full episode

The harvester is **incremental**: it tracks what it has already downloaded and only fetches new segments on subsequent runs, avoiding redundant work.

### Curation Pipeline (`orin-nano`)

Once raw clips exist, the curation scripts on `orin-nano` perform quality filtering and preparation:

- **`curate_refs.py`** — the main curation script that isolates the Great Sage voice track, applies denoising, normalizes loudness, and runs STT (speech-to-text) to generate reference transcripts.
- **`filter_pure_sage.py`** — a regex-based filter that scans transcripts and keeps only lines where the Great Sage is the sole speaker, discarding multi-character or narrator segments.

### Inspection Playbook (Control Node)

The `inspect-tts-env.yml` playbook runs from the control node and uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` into `/tmp/orin-tts-inspect/` locally. This allows review and version-control diffing without SSH-ing into the node.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

1. **`deploy_raphael_harvester.yml`** targets `worker-01` (configurable via `target_worker` variable, defaults to `worker-01`). It runs with `become: true` (root privileges) under the `maynard` user context.
2. The playbook creates the directory tree (`/opt/raphael-tts/`, `/opt/raphael-tts/dataset/`) with `0755` permissions owned by `maynard`.
3. Source URLs are stored as base64-encoded strings in playbook variables (`ep1_url_b64`, `ep2_url_b64`, `s1_full_url_b64`, `raphael_s2_clip_b64`) and decoded at runtime.
4. The `sources.txt` manifest is written inline via a heredoc (`INNER_EOF`), pairing each decoded URL with its time ranges.
5. The `harvest_dataset.py` script is deployed to `/opt/raphael-tts/scripts/`.

### Data Flow

```
sources.txt → harvest_dataset.py → raw clips in dataset/
                                         ↓
                              (manual or scripted transfer)
                                         ↓
              orin-nano: curate_refs.py → filtered, normalized WAVs + transcripts
                                         ↓
              filter_pure_sage.py → Great Sage-only dialogue lines
                                         ↓
                              Piper TTS training dataset
```

### Key Playbook Variables

| Variable | Value | Role |
|----------|-------|------|
| `raphael_user` | `maynard` | File ownership |
| `raphael_dir` | `/opt/raphael-tts` | Root working dir |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Clip staging |
| `dataset_root` | `/opt/raphael-tts-dataset` | Curation workspace (orin-nano) |
| `fetch_dir` | `/tmp/orin-tts-inspect` | Local inspection copy |

### Recent Pipeline Changes

Recent commits show the pipeline integrating with the broader homelab RAG (Retrieval-Augmented Generation) system:

- **`sync_rag`** now includes OtterWiki and sends deleted document paths during incremental syncs, keeping the vector store in Qdrant current.
- **Qdrant sync** runs on every commit, ensuring the knowledge base stays fresh.
- The harness uses a **4-phase state machine** (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) for safe tool execution, with a tool safety invariant synced against `harness_policy.MUTATING_TOOLS`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal — training a Piper TTS voice model for the Great Sage character |
| **STT** | Speech-to-Text | Used in curation to generate transcripts from audio clips for filtering |
| **RAG** | Retrieval-Augmented Generation | The pipeline feeds curated data into the homelab's RAG knowledge base via `sync_rag` |
| **IaC** | Infrastructure as Code | Entire pipeline is deployed via Ansible playbooks in `homelab-iac` |
| **ffmpeg** | Fast Forward Moving Picture Experts Group | The audio tool used for silence detection and clip slicing |
| **WAV** | Waveform Audio File Format | Standard uncompressed audio format for TTS training inputs |
| **KV-cache** | Key-Value Cache | Referenced in harness state management; stores intermediate results between pipeline phases |
| **OOM** | Out of Memory | Relevant when processing large audio batches on resource-constrained nodes like `orin-nano` |
| **TTL** | Time to Live | Governs cache expiry in the RAG sync pipeline to prevent stale entries |
| **Heredoc** | Here Document | Bash syntax used in the playbook to write `sources.txt

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:10 PM EST.*
