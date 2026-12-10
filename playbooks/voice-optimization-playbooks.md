# Voice Optimization Playbooks

## Overview
The homelab is configured with several services to optimize and manage voice synthesis and processing. These services include a speech synthesis engine, a web API for voice requests, and a background watchdog to ensure system stability.

## Installed/Configured Services

| Service/Component | Description |
|-------------------|-------------|
| **Kokoro Engine** | A high-performance speech synthesis engine. |
| **Web API** | A RESTful API for submitting voice synthesis requests. |
| **Background Watchdog** | Monitors system health and restarts services if necessary. |

## Service Details

### Kokoro Engine
- **Function**: Converts text to speech using advanced neural network models.
- **Deployment**: Deployed on a Jetson Orin Nano (`orin-nano`).
- **Ports**: 
  - HTTP: 8080
  - HTTPS: 8443

### Web API
- **Function**: Receives voice synthesis requests and forwards them to the Kokoro Engine.
- **Deployment**: Deployed on a Raspberry Pi 4 (`pi4-worker-01`).
- **Ports**: 
  - HTTP: 5000

### Background Watchdog
- **Function**: Monitors the health of the Kokoro Engine and restarts it if it fails.
- **Deployment**: Deployed on a Raspberry Pi 4 (`pi4-worker-01`).
- **Ports**: None

## Deployment and Wiring

### Playbooks
- **Deploy Kokoro Engine**: `homelab-iac/playbooks/deploy-orin-kokoro.yml`
- **Deploy Web API**: `homelab-iac/playbooks/deploy_raphael_train_z170n.yml`

### Systemd Units
- **Kokoro Engine Service**: `kokoro.service`
  ```ini
  [Unit]
  Description=Kokoro Speech Synthesis Engine
  After=network.target

  [Service]
  ExecStart=/usr/local/bin/kokoro-engine --port 8080
  Restart=always

  [Install]
  WantedBy=multi-user.target
  ```

- **Web API Service**: `web-api.service`
  ```ini
  [Unit]
  Description=Web API for Voice Requests
  After=network.target

  [Service]
  ExecStart=/usr/local/bin/web-api --port 5000
  Restart=always

  [Install]
  WantedBy=multi-user.target
  ```

- **Background Watchdog Service**: `watchdog.service`
  ```ini
  [Unit]
  Description=Background Watchdog for System Health
  After=network.target

  [Service]
  ExecStart=/usr/local/bin/watchdog --interval 180
  Restart=always

  [Install]
  WantedBy=multi-user.target
  ```

### Data Flows
1. **User Request**: A user submits a voice synthesis request via the Web API.
2. **Web API**: The Web API receives the request and forwards it to the Kokoro Engine.
3. **Kokoro Engine**: The Kokoro Engine processes the request and generates the voice output.
4. **Web API**: The Web API returns the generated voice output to the user.
5. **Background Watchdog**: The Background Watchdog monitors the health of the Kokoro Engine and restarts it if it fails.

## Conclusion
The homelab is configured with a robust system for voice synthesis and processing. The Kokoro Engine handles the actual speech synthesis, the Web API provides a user-friendly interface, and the Background Watchdog ensures system stability. This setup allows for efficient and reliable voice synthesis in a homelab environment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:27 PM EST.*
