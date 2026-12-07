# Tier-0 Router & Appliance Playbooks

## Overview

The Tier-0 layer is the fast-triage and edge-compute stratum of the homelab. It comprises two distinct deployments: a **lightweight Alpine appliance node** (Raspberry Pi 4) that handles baseline network and system duties, and a **Tier-0 router LLM** running on the Orin Nano that provides sub-second intent classification before requests are escalated to heavier models. A companion migration playbook (`migrate-tier0-to-orin-nano.yml`) consolidates sensory, voice, and RAG sidecars onto the Orin Nano's NVMe storage, decommissioning them from the AGX Orin.

---

## 1. What Is Installed & Configured

### Appliance Node (Raspberry Pi 4)

| Attribute | Detail |
|-----------|--------|
| **Hostname** | `appliance` |
| **IP** | `192.168.1.167` |
| **Hardware** | Raspberry Pi 4 Model B Rev 1.5, 4 cores @ 1.5 GHz |
| **OS** | Alpine Linux (uses `apk`, OpenRC init) |
| **User** | `maynard` (passwordless sudo) |

**Installed packages:** `bash`, `curl`, `dnsmasq`, `dosfstools`, `e2fsprogs`, `git`, `iptables`, `openssh`, `openssh-client`, `openssl`, `py3-pip`, `py3-virtualenv`, `python3`, `sudo`.

**Enabled OpenRC services:** `sshd`, `acpid`, `syslog`.

### Tier-0 Router (Orin Nano)

| Attribute | Detail |
|-----------|--------|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-3B-Instruct Q4_K_M (GGUF) |
| **Inference engine** | `llama-server` (precompiled ARM64 SM87 binaries) |
| **Port** | `8085` |
| **Context window** | 8192 tokens |
| **GPU offload** | All layers (`--n-gpu-layers 99`) |
| **Systemd unit** | `raphael-router.service` |

### Tier-0 Sidecars (Orin Nano — migrated from AGX Orin)

| Service | Port | Function |
|---------|------|----------|
| `raphael-stt` | `8001` | Speech-to-text (faster-whisper `small.en`, int8) |
| `raphael-tts` | `8880` | Text-to-speech (Kokoro-82M ONNX + custom DSP) |
| `raphael-rag` | `8002` | RAG API backed by Qdrant (`6333`) |

---

## 2. What Each Service Does in Plain English

### Appliance Node

The Raspberry Pi 4 acts as a **network utility box**. It runs `dnsmasq` for DNS/DHCP, `iptables` for firewall rules, and exposes SSH for management. It carries no AI workload — its role is infrastructure plumbing at the network edge.

### Raphael Router (`raphael-router.service`)

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly without waking a larger model. Running on the Orin Nano with full GPU offload, it delivers sub-second latency.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model for domain-specific terms like "SeaweedFS," "Qdrant," and "Proxmox."

### TTS Sidecar (`raphael-tts`)

Serves **Kokoro-82M** (ONNX format) for text-to-speech. A custom DSP layer (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to give the voice a distinctive character. The model and voice bundle are pre-staged from `ai-master`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector database on port `6333`. It stores embeddings of homelab documentation and code, enabling the router or heavier models to pull relevant context before answering.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target Host(s) | Purpose |
|----------|---------------|---------|
| `appliance.yml` | `appliance` | Install packages, configure sudo, enable OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Package binaries from AGX, deploy router on Orin |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano`, then `agx-orin` | Stand up sidecars on Orin, decommission from AGX |

### Router Deployment Detail (`deploy_tier0_router.yml`)

1. **Binary staging:** Archives `/opt/llama.cpp/build/bin` from `agx-orin`, fetches the tarball to the control plane, then unarchives it on `orin-nano` into `/opt/llama.cpp/build/`.
2. **Model download:** Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/` (300 s timeout).
3. **Systemd unit:** Writes `/etc/systemd/system/raphael-router.service` with `ExecStart` pointing to `llama-server` with flags `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`. Sets `LD_LIBRARY_PATH` to include CUDA libs.
4. **Enable & start:** `daemon_reload: true`, `enabled: true`, `state: started`. A handler restarts the service if the unit file changes.

### Sidecar Migration Detail (`migrate-tier0-to-orin-nano.yml`)

1. **System deps:** Installs `ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, `curl` via `apt`.
2. **Directory structure:** Creates `/opt/raphael-multimodal/{stt,tts,tts/kokoro}` and `/opt/raphael-rag/{qdrant_storage,cache}` on NVMe.
3. **Python venv:** Isolated venv at `/opt/raphael-multimodal/venv` with `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model assets:** Copies Kokoro ONNX model + voices from `/tmp/kokoro-stage/` on the control plane.
5. **Service enablement:** Enables and starts `raphael-stt`, `raphael-tts`, `raphael-rag` via systemd.
6. **Health verification:** Polls `http://localhost:{port}/health` on each service (10 retries, 2 s delay).
7. **Decommission:** Stops and disables the same three services on `agx-orin` (`failed_when: false` for idempotency).

### Data Flow Summary

```
User Request
    │
    ▼
raphael-router (orin-nano:8085)  ──►  Intent Classification
    │                                        │
    │  simple query?                         │ complex?
    ▼                                        ▼
  Direct answer              Escalate to heavier model
                                    │
                          ┌─────────┼─────────┐
                          ▼         ▼         ▼
                     raphael-stt  raphael-tts  raphael-rag
                      (:8001)      (:8880)      (:8002)
                                                   │
                                                   ▼
                                              Qdrant (:6333)
```

### Key Design Decisions

- **Hardware-agnostic playbooks:** Per the Flux-Resilient Hardware rule, no playbooks hardcode block paths or interface names. Hardware specs live in `~/homelab-iac/hardware/<node>.yaml` as the sole source of truth.
- **Stateless control plane:** The `offload-thread-state.yml` playbook migrates `chat_threads.json` to Orin Nano NVMe and removes local state files from `ai-master`, keeping the control plane ephemeral.
- **Binary reuse over compilation:** Rather than compiling `llama.cpp` on the Orin Nano (slow on ARM), pre-built SM87 binaries are packaged from the AGX Orin and shipped via the control plane.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:53 AM EST.*
