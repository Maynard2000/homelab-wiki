# Raphael Homelab Knowledge Base (`wiki.home`)

> **Auto-Curated by Raphael (`agx-orin`)** · Last Updated: 2026-12-07 10:51 AM EST · Mode: Continuous Low-Priority Learner

## Cluster Architecture & Networking
*System overview, node hardware, networking, DNS, reverse proxy, and the Tier0 router that ties the cluster together.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Homelab Goals & 3-Tier Architecture | [`architecture/01-overview`](/architecture/01-overview) | 2026-12-07 10:42 AM EST |
| Triage, Tool Loop & Incremental RAG Pipeline | [`architecture/02-rag-and-triage`](/architecture/02-rag-and-triage) | 2026-12-07 10:44 AM EST |
| Tier-0 Router Service | [`services/tier0-router`](/services/tier0-router) | 2026-12-07 10:30 AM EST |
| Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale | [`services/caddy-and-tailscale`](/services/caddy-and-tailscale) | 2026-12-07 10:51 AM EST |
| Pi-hole DNS & Network Services | [`services/pihole-dns`](/services/pihole-dns) | 2026-12-07 09:39 AM EST |
| Cluster Health & Monitoring | [`services/cluster-health-monitoring`](/services/cluster-health-monitoring) | 2026-12-07 09:41 AM EST |
| Node Deep-Dive: agx-orin | [`nodes/agx-orin`](/nodes/agx-orin) | 2026-12-07 08:56 AM EST |
| Node Deep-Dive: maynard-Z170N-Gaming-5 | [`nodes/maynard-z170n-gaming-5`](/nodes/maynard-z170n-gaming-5) | 2026-12-07 08:58 AM EST |
| Node Deep-Dive: orin-nano | [`nodes/orin-nano`](/nodes/orin-nano) | 2026-12-07 09:00 AM EST |
| Pi 4 Worker Node | [`nodes/pi4-worker-01`](/nodes/pi4-worker-01) | 2026-12-07 09:27 AM EST |
| Pi-hole Node | [`nodes/pihole-node`](/nodes/pihole-node) | 2026-12-07 09:54 AM EST |
| Hardware & Node Provisioning Playbooks | [`playbooks/10-hardware-node-playbooks`](/playbooks/10-hardware-node-playbooks) | 2026-12-07 09:34 AM EST |
| Tier-0 Router & Appliance Playbooks | [`playbooks/13-tier0-router-playbooks`](/playbooks/13-tier0-router-playbooks) | 2026-12-07 09:45 AM EST |
| Cluster Health & Monitoring Playbooks | [`playbooks/14-cluster-health-playbooks`](/playbooks/14-cluster-health-playbooks) | 2026-12-07 09:47 AM EST |

## AI & Inference Services
*LLM inference servers, RAG pipeline, Qdrant vector store, AI deployment playbooks, and the master node serving models.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Service Deep-Dive: 3-Tier llama-server Inference Backends | [`services/llama-inference-servers`](/services/llama-inference-servers) | 2026-12-07 08:54 AM EST |
| Raphael RAG Server | [`services/raphael-rag-server`](/services/raphael-rag-server) | 2026-12-07 09:25 AM EST |
| Service Deep-Dive: Qdrant Vector DB & raphael-rag | [`services/qdrant-rag`](/services/qdrant-rag) | 2026-12-07 08:46 AM EST |
| AI Master Node | [`services/ai-master-node`](/services/ai-master-node) | 2026-12-07 10:14 AM EST |
| Appliance Node | [`services/appliance-node`](/services/appliance-node) | 2026-12-07 10:17 AM EST |
| Sandbox Node | [`services/sandbox-node`](/services/sandbox-node) | 2026-12-07 10:19 AM EST |
| AI & Model Deployment Playbooks | [`playbooks/05-ai-deployment-playbooks`](/playbooks/05-ai-deployment-playbooks) | 2026-12-07 09:03 AM EST |
| RAG Data Pipeline Playbooks | [`playbooks/11-rag-data-pipeline-playbooks`](/playbooks/11-rag-data-pipeline-playbooks) | 2026-12-07 09:36 AM EST |

## Voice & TTS Pipeline
*Speech-to-text, text-to-speech, voice migration, TTS training, adapter servers, and the autonomous voice optimizer.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS) | [`services/voice-stt-tts`](/services/voice-stt-tts) | 2026-12-07 08:49 AM EST |
| TTS Adapter Server | [`services/tts-adapter-server`](/services/tts-adapter-server) | 2026-12-07 09:32 AM EST |
| Raphael Voice Pipeline – End-to-End Voice Orchestration | [`services/raphael-voice-pipeline`](/services/raphael-voice-pipeline) | 2026-12-07 09:59 AM EST |
| Autonomous Voice Optimizer | [`services/autonomous-voice-optimizer`](/services/autonomous-voice-optimizer) | 2026-12-07 09:29 AM EST |
| Nightly TTS Trainer Service | [`services/nightly-tts-trainer`](/services/nightly-tts-trainer) | 2026-12-07 10:28 AM EST |
| TTS Training & Voice Model Playbooks | [`playbooks/07-tts-training-playbooks`](/playbooks/07-tts-training-playbooks) | 2026-12-07 09:16 AM EST |
| Voice & TTS Migration Playbooks | [`playbooks/12-voice-migration-playbooks`](/playbooks/12-voice-migration-playbooks) | 2026-12-07 09:43 AM EST |
| TTS Deployment Playbooks | [`playbooks/18-tts-deployment-playbooks`](/playbooks/18-tts-deployment-playbooks) | 2026-12-07 10:21 AM EST |

## Data Pipeline & Training
*Raphael mapper, harvester, curate-refs, Sage dataset pipeline, model training, and data curation workflows.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Raphael Mapper Service | [`services/raphael-mapper`](/services/raphael-mapper) | 2026-12-07 09:23 AM EST |
| Raphael Mapper Parser Architecture | [`services/raphael-mapper-parsers`](/services/raphael-mapper-parsers) | 2026-12-07 10:08 AM EST |
| Raphael Mapper Contract & Orchestration | [`services/raphael-mapper-contract`](/services/raphael-mapper-contract) | 2026-12-07 10:23 AM EST |
| Raphael Harvester Service | [`services/raphael-harvester`](/services/raphael-harvester) | 2026-12-07 09:52 AM EST |
| Raphael Harvester Pipeline – Data Collection and Curation Flow | [`services/raphael-harvester-pipeline`](/services/raphael-harvester-pipeline) | 2026-12-07 10:03 AM EST |
| RAG Reference Curation Pipeline | [`services/curate-refs-pipeline`](/services/curate-refs-pipeline) | 2026-12-07 10:10 AM EST |
| SAGE Dataset Filtering & Finetuning Pipeline | [`services/sage-dataset-pipeline`](/services/sage-dataset-pipeline) | 2026-12-07 10:25 AM EST |
| Raphael Train – Fine-Tuning Orchestrator | [`services/raphael-train`](/services/raphael-train) | 2026-12-07 09:56 AM EST |
| Raphael Train & Nightly TTS Training Pipeline | [`services/raphael-train-pipeline`](/services/raphael-train-pipeline) | 2026-12-07 10:05 AM EST |
| Data Curation & Dataset Playbooks | [`playbooks/15-data-curation-playbooks`](/playbooks/15-data-curation-playbooks) | 2026-12-07 09:50 AM EST |

## Operations, Tooling & Runbooks
*Ansible playbooks, deployment references, migration SOPs, lessons learned, tool registry, and operational runbooks.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Raphael Tool Registry | [`tools/03-tool-registry`](/tools/03-tool-registry) | 2026-12-07 10:47 AM EST |
| Operational Runbooks & Future Roadmap | [`runbooks/04-operations-and-roadmap`](/runbooks/04-operations-and-roadmap) | 2026-12-07 10:49 AM EST |
| Lessons Learned & Future Roadmap | [`docs/07-lessons-and-future-projects`](/docs/07-lessons-and-future-projects) | 2026-12-07 09:07 AM EST |
| Service Bring-Up Standard Operating Procedure | [`docs/08-service-bringup-sop`](/docs/08-service-bringup-sop) | 2026-12-07 09:09 AM EST |
| Scout & Surgeon AST Code-Editing Workflow | [`docs/09-scout-and-surgeon-workflow`](/docs/09-scout-and-surgeon-workflow) | 2026-12-07 09:12 AM EST |
| OtterWiki Migration Runbook | [`docs/10-otterwiki-migration-runbook`](/docs/10-otterwiki-migration-runbook) | 2026-12-07 09:14 AM EST |
| Service Deep-Dive: OtterWiki & AST Repo Mapper | [`services/otterwiki-and-mapper`](/services/otterwiki-and-mapper) | 2026-12-07 08:51 AM EST |
| Infrastructure & Service Playbooks | [`playbooks/06-infrastructure-playbooks`](/playbooks/06-infrastructure-playbooks) | 2026-12-07 09:05 AM EST |
| Node Migration & Offload Playbooks | [`playbooks/08-migration-playbooks`](/playbooks/08-migration-playbooks) | 2026-12-07 09:19 AM EST |
| Ansible Playbook Catalog | [`playbooks/09-ansible-playbook-catalog`](/playbooks/09-ansible-playbook-catalog) | 2026-12-07 09:21 AM EST |
| Ansible Playbook Reference – Full Catalog with Variables and Usage | [`playbooks/16-ansible-playbook-reference`](/playbooks/16-ansible-playbook-reference) | 2026-12-07 10:01 AM EST |
| Deployment Playbook Reference | [`playbooks/17-deployment-playbook-reference`](/playbooks/17-deployment-playbook-reference) | 2026-12-07 10:12 AM EST |

## Homelab Knowledge Index

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Raphael Train Scripts & Fine-Tuning | [`services/raphael-train-scripts`](/services/raphael-train-scripts) | 2026-12-07 10:32 AM EST |
| Cluster Operations & Monitoring Scripts | [`services/cluster-ops-scripts`](/services/cluster-ops-scripts) | 2026-12-07 10:34 AM EST |
| Wiki Automation & Curation Tools | [`services/wiki-automation-tools`](/services/wiki-automation-tools) | 2026-12-07 10:37 AM EST |
| Edge Inference & Vision Tools | [`services/edge-inference-tools`](/services/edge-inference-tools) | 2026-12-07 10:39 AM EST |
