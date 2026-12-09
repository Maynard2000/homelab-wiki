# Tier-0 Router & Appliance Playbooks

## Overview

The Tier-0 layer is the fast-triage and edge-compute stratum of the homelab. It comprises two distinct deployments: a **lightweight Alpine appliance node** (Raspberry Pi 4) handling baseline network and system duties, and a **Tier-0 router LLM** running on the Orin Nano that provides sub-second intent classification before requests escalate to heavier models. A companion migration playbook (`migrate-tier0-to-orin-nano.yml`) consolidates sensory, voice, and RAG sidecars onto the Orin Nano's NVMe storage, decommissioning them from the AGX Orin.

---

## 1. What Is Installed & Configured

### Node Inventory

| Node | Role |
|------|------|
| `appliance` (`192.168.1.167`) | Alpine edge appliance (Pi 4) |
| `orin-nano` | Tier-0 router LLM + sidecars |

### Appliance Node (Raspberry Pi 4)

- **Hardware:** Raspberry Pi 4 Model B Rev 1.5, 4 cores @ 1.5 GHz
- **OS:** Alpine Linux (`apk`, OpenRC init)
- **User:** `maynard` (passwordless sudo)
- **NIC:** `eth0` up at 1000 Mb/s (`bcmgenet` driver)

**Installed packages:** `bash`, `curl`, `dnsmasq`, `dosfstools`, `e2fsprogs`, `git`, `iptables`, `openssh`, `openssh-client`, `openssl`, `py3-pip`, `py3-virtualenv`, `python3`, `sudo`.

**Enabled OpenRC services:** `sshd`, `acpid`, `syslog`.

### Tier-0 Router (Orin Nano)

- **Model:** Qwen2.5-3B-Instruct Q4_K_M (GGUF)
- **Inference engine:** `llama-server` (precompiled ARM64 SM87 binaries)
- **Port:** `8085`
- **Context window:** 8192 tokens
- **GPU offload:** All layers (`--n-gpu-layers 99`)
- **Systemd unit:** `raphael-router.service`

### Tier-0 Sidecars (Orin Nano — migrated from AGX Orin)

| Service | Port | Function |
|---------|------|----------|
| `raphael-stt` | `8001` | Speech-to-text (faster-whisper `small.en`, int8) |
| `raphael-tts` | `8880` | Text-to-speech (Kokoro-82M ONNX) |
| Qdrant | `6333` | Vector store for RAG |
| RAG API | `8002` | Retrieval-augmented generation endpoint |

---

## 2. What Each Service Does (Plain English)

- **`dnsmasq` (appliance):** Lightweight DNS forwarder and DHCP server for local network name resolution.
- **`raphael-router` (Orin Nano):** A small 3B-parameter language model that classifies incoming user intent in under a second, deciding which downstream model or service should handle the request. It runs on port `8085` with full GPU offload for minimal latency.
- **`raphael-stt` (Orin Nano):** A FastAPI server wrapping `faster-whisper` (small.en, int8) that transcribes uploaded audio. Includes a homelab vocabulary prompt so domain-specific terms (Raphael, SeaweedFS, Proxmox, etc.) are recognized accurately.
- **`raphael-tts` (Orin Nano):** Kokoro-82M ONNX model served via FastAPI, producing speech output with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for a "Great Sage" voice character.
- **Qdrant + RAG API (Orin Nano):** Qdrant stores embeddings; the RAG API on port `8002` retrieves relevant context from the vector store to augment LLM prompts with homelab-specific knowledge.

---

## 3. How It Is Deployed & Wired Together

### Playbook Flow

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine config |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Router LLM |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecars |

### Deployment Details

**`appliance.yml`** installs packages via `community.general.apk`, configures passwordless sudo for `maynard` and the `wheel` group, and enables `sshd`, `acpid`, and `syslog` through OpenRC.

**`deploy_tier0_router.yml`** is a two-play playbook:

1. **Play 1 (hosts: `agx-orin`):** Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` and fetches it to the control plane.
2. **Play 2 (hosts: `orin-nano`):** Unarchives the precompiled ARM64 SM87 binaries into `/opt/llama.cpp/build/`, downloads the Qwen2.5-3B-Instruct Q4_K_M GGUF from Hugging Face into `/opt/models/`, then installs and enables `raphael-router.service`.

The systemd unit sets `LD_LIBRARY_PATH` to include both the llama build directory and `/usr/local/cuda/lib64`, runs as user `maynard`, and restarts automatically on failure (`RestartSec=5`).

**`migrate-tier0-to-orin-nano.yml`** creates the directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`, provisions a Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI dependencies, copies pre-staged Kokoro ONNX model and voice bundles, writes the STT server script with the homelab vocabulary prompt, and deploys the DSP parameter file (`raphael_dsp.json`).

### Data Flow

```
User Request
  → raphael-router (:8085) — intent classification
    → STT (:8001) if audio input
    → RAG API (:8002) → Qdrant (:6333) for context retrieval
    → TTS (:8880) if voice output needed
    → Escalate to heavier model on AGX Orin
```

All Orin Nano services bind to `0.0.0.0` on their respective ports, making them reachable from the control plane and other homelab nodes. The appliance node serves as the network edge, providing DNS/DHCP and SSH access for initial provisioning.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:30 AM EST.*
