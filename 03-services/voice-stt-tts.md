# Page: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Purpose & Architecture

The homelab's voice pipeline enables Raphael to **listen** (STT) and **speak** (TTS). Both capabilities are hosted on the Orin Nano (`orin-nano` / `192.168.1.116`), leveraging its CUDA-accelerated ARM GPU for real-time inference. The architecture includes three TTS engines and a single STT service:

| Service | Engine | Port | Host |
|---|---|---|---|
| STT | Faster-Whisper | `8001` | `orin-nano` (`192.168.1.116`) |
| TTS (primary) | Kokoro-82M ONNX | `8880` | `orin-nano` (`192.168.1.116`) |
| TTS (legacy) | Piper ONNX | `8880` | `agx-orin` |
| TTS (training) | GPT-SoVITS | — | `orin-nano` (`192.168.1.116`) |

The **Kokoro-82M** sidecar is the current production TTS engine. It's a FastAPI app that loads a quantized ONNX model (`kokoro-v1.0.onnx`) with a voices binary (`voices-v1.0.bin`) and applies custom DSP post-processing via `raphael_dsp.json` before returning audio bytes. The engine and DSP config are lazily loaded on first request to minimize startup time.

**Faster-Whisper** handles STT at `STT_URL` (`http://orin-nano:8001/v1/audio/transcriptions`), exposing an OpenAI-compatible transcription endpoint.

The **voice evolution** tells the story: the lab started with **Piper** (a lightweight ONNX TTS using `en_US-amy-medium`), fine-tuned a custom "Raphael" voice via PyTorch Lightning on the ThinkPad P53, exported it to ONNX, and deployed it to the AGX Orin. That legacy service has since been superseded by Kokoro-82M on the Orin Nano, with **GPT-SoVITS** running nightly autonomous training to further refine voice quality.

## Configuration & Components

### Kokoro TTS Sidecar (Primary)

The Kokoro server lives at `/opt/raphael-multimodal/tts`.

### Configuration Files

- **config.py**: Contains environment variables and paths for the TTS and STT services. Key variables include `STT_URL` and `TTS_URL`.

### Deployment

#### Deploying on Orin Nano

The `deploy_raphael_tts_ubuntu.yml` playbook deploys the Kokoro TTS engine and Faster-Whisper STT service on the Orin Nano. It installs necessary dependencies, creates directory structures, and sets up the Python environment.

#### Deploying on AGX Orin

The `deploy_raphael_tts_alpine.yml` playbook deploys the legacy Piper TTS engine on the AGX Orin. It installs dependencies, creates directory structures, and sets up the Python environment.

#### Migrating Voice Models

The `migrate-raphael-voice.yml` playbook exports a fine-tuned voice model from the ThinkPad P53 to the Orin Nano. It finds the latest checkpoint, exports it to ONNX format, and copies the configuration file.

#### Nightly Training

The `nightly-tts-train.yml` playbook configures an autonomous nightly training process for the GPT-SoVITS voice optimizer. It removes deprecated scripts, copies the new optimizer script, sets up sudo privileges for the `maynard` user, and creates a systemd service to run the training process.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **STT**: Faster-Whisper runs on port `8001`.
- **TTS (primary)**: Kokoro-82M ONNX runs on port `8880`.
- **TTS (legacy)**: Piper ONNX runs on port `8880`.

### Systemd Services

- **raphael-tts**: Manages the Kokoro TTS engine.
- **gpt-sovits-backend**: Manages the GPT-SoVITS voice optimizer.

### Playbooks

- **deploy_raphael_tts_ubuntu.yml**: Deploys the Kokoro TTS engine and Faster-Whisper STT service on the Orin Nano.
- **deploy_raphael_tts_alpine.yml**: Deploys the legacy Piper TTS engine on the AGX Orin.
- **migrate-raphael-voice.yml**: Exports a fine-tuned voice model from the ThinkPad P53 to the Orin Nano.
- **nightly-tts-train.yml**: Configures an autonomous nightly training process for the GPT-SoVITS voice optimizer.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **STT**: Speech-to-Text
- **TTS**: Text-to-Speech
- **ONNX**: Open Neural Network Exchange
- **FastAPI**: A modern, fast (high-performance) web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **CUDA**: Compute Unified Device Architecture by NVIDIA, a parallel computing platform and application programming interface (API) model created by NVIDIA for general computing on graphical processing units (GPUs).
- **PyTorch Lightning**: A lightweight wrapper around PyTorch that simplifies the process of building and training neural networks.
- **systemd**: A system and service manager for Linux operating systems.
- **ansible**: An open-source automation tool that automates configuration management, application deployment, and task automation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:04 AM EST.*
