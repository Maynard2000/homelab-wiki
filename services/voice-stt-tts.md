# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## 1. What Is Installed & Configured

The homelab runs a **multi-hop voice pipeline** that converts spoken input to text (STT) and synthesises spoken responses (TTS) across two edge nodes, with a nightly training loop for voice quality.

| Node | Role | Key Services |
|---|---|---|
| `orin-nano` (`192.168.1.116`) | Tier-0 sensory hub | STT (8001), Kokoro TTS (8880), GPT-SoVITS training |
| `z170n` (`192.168.1.103`) | GPU inference node | RVC voice conversion (8890), llama-server (8080) |

**Legacy nodes retired:** `thinkpad-p53` and `worker-01` previously hosted standalone Piper TTS instances (`raphael-tts.service`). Both are now stopped and disabled via `migrate-raphael-voice.yml`.

---

## 2. What Each Component Does

### Speech-to-Text — `raphael-stt` on `orin-nano:8001`

- **Engine:** `faster-whisper` running the `small.en` model at `int8` precision.
- **Endpoint:** `POST /v1/audio/transcriptions` (OpenAI-compatible).
- **Homelab vocabulary prompt:** A hardcoded `HOMELAB_PROMPT` biases Whisper toward correct transcription of terms like *SeaweedFS*, *Qdrant*, *Proxmox*, *Tailscale*, etc.
- **Health check:** `GET /health` returns `{"status": "ok", "node": "orin-nano", "model": "small.en"}`.
- **Runtime:** Python venv at `/opt/raphael-multimodal/venv`, served via FastAPI + Uvicorn.

### Text-to-Speech — `raphael-tts` on `orin-nano:8880`

- **Engine:** Kokoro-82M ONNX (`kokoro-v1.0.onnx` + `voices-v1.0.bin`).
- **Voice:** `af_aoede` at `speed=0.94`.
- **Output:** 24 kHz mono WAV (~1.7 s synthesis latency).
- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible).
- **Custom DSP layer:** A `raphael_dsp.json` applies mathematically fitted post-processing:
  - Pitch lift: 1.08
  - Pre-emphasis: 0.085
  - Three-tap comb filter at 8.0 / 15.5 / 24.0 ms with gains 0.315 / 0.2163 / 0.1275
  - Stereo widening: 6.8 ms
  - Fitted MSE loss: 0.20101

### Neural Voice Conversion — `raphael-rvc` on `z170n:8890`

- **Model:** Custom RVC v2 (`great_sage_en.pth` + `great_sage_en.index`).
- **Training data:** 68 verified Mallorie Rodak English dub clips, 400 epochs, IVF298 index at 40 kHz.
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`), co-resident with `llama-server` at ~10,485 / 11,264 MiB VRAM (~0.4% headroom).

### Nightly Voice Optimizer — `raphael-tts-nightly-train` on `orin-nano`

- **Systemd unit:** `raphael-tts-nightly-train.service` (Type=oneshot), triggered daily at 03:00 via `raphael-tts-nightly-train.timer`.
- **Script:** `autonomous_voice_optimizer.py` at `/opt/raphael-tts-dataset/train_sage/`.
- **GPT-SoVITS backend:** Managed via `gpt-sovits-backend.service` with passwordless sudo scoped to only TTS-related systemctl commands.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Original STT + TTS + vision sidecars |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Tier-0 migration (STT, TTS, RAG) |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export fine-tuned ONNX, retire legacy |
| `nightly-tts-train.yml` | `orin-nano` | Nightly GPT-SoVITS training loop |

### Multi-Hop Voice Pipeline Data Flow

1. **Hop 0 — Opener playback:** Pre-recorded openers served from `/static/openers/` at 0 ms, followed by a 380 ms cadence pause. The spoken body is capped to the first 2 declarative sentences (≤260 chars) and fetched in parallel while the opener plays.
2. **Hop 1 — Base prosody synthesis** (`orin-nano:8880`): Kokoro-82M generates 24 kHz mono WAV.
3. **Hop 2 — Neural voice conversion** (`z170n:8890`): RVC v2 transforms the base voice into the Great Sage persona.

### Configuration Wiring (`config.py`)

- `STT_URL` → `http://192.168.1.116:8001/v1/audio/transcriptions`
- `TTS_URL` → `http://192.168.1.116:8880/v1/audio/speech`
- Both resolve via `ORIN_NANO_HOST` env var (default `192.168.1.116`).

### Systemd Units

- `raphael-stt.service` — FastAPI/Uvicorn on port 8001
- `raphael-tts.service` — Kokoro TTS on port 8880
- `raphael-rvc.service` — RVC voice conversion on port 8890
- `raphael-tts-nightly-train.service` — oneshot training job
- `raphael-tts-nightly-train.timer` — 03:00 daily trigger

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **STT** | Speech-to-Text | Converts spoken commands into text for the LLM pipeline |
| **TTS** | Text-to-Speech | Synthesises spoken responses from LLM output |
| **RVC** | Retrieval-based Voice Conversion | Transforms base TTS voice into the Great Sage persona |
| **ONNX** | Open Neural Network Exchange | Portable model format enabling CPU/GPU inference without framework dependencies |
| **DSP** | Digital Signal Processing | Post-processing (pitch, comb filters) that shapes the voice character |
| **MSE** | Mean Squared Error | Loss metric used to fit DSP parameters to the target voice |
| **VRAM** | Video RAM | GPU memory; RVC + llama-server nearly saturate z170n's 11 GB |
| **IVF** | Inverted File Index | RVC index structure (IVF298) for efficient voice similarity search |
| **WAV** | Waveform Audio File | Output format for TTS

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:35 AM EST.*
