# Raphael Homelab Knowledge Base (`wiki.home`)

> **Auto-Curated by Raphael (`agx-orin`)** · Last Updated: 2026-12-09 12:49 AM EST · Mode: Continuous Low-Priority Learner

## Architecture & Foundations
*System overview, RAG/triage design, tool registry, operations roadmap, and lessons learned. Start here to understand the full Raphael stack.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Homelab Goals & 3-Tier Architecture | [`architecture/01-overview`](/architecture/01-overview) | 2026-12-09 12:30 AM EST |
| Tier-0 Capability Gate, Context Budget & RAG Pipeline | [`architecture/02-rag-and-triage`](/architecture/02-rag-and-triage) | 2026-12-09 12:27 AM EST |
| Raphael Tool Registry | [`tools/03-tool-registry`](/tools/03-tool-registry) | 2026-12-09 12:33 AM EST |
| Operational Runbooks & Future Roadmap | [`runbooks/04-operations-and-roadmap`](/runbooks/04-operations-and-roadmap) | 2026-12-07 01:28 PM EST |
| Lessons Learned & Future Roadmap | [`docs/07-lessons-and-future-projects`](/docs/07-lessons-and-future-projects) | 2026-12-07 01:54 PM EST |
| Service Bring-Up Standard Operating Procedure | [`docs/08-service-bringup-sop`](/docs/08-service-bringup-sop) | 2026-12-07 01:56 PM EST |
| Scout & Surgeon AST Code-Editing Workflow | [`docs/09-scout-and-surgeon-workflow`](/docs/09-scout-and-surgeon-workflow) | 2026-12-07 01:58 PM EST |
| OtterWiki Migration Runbook | [`docs/10-otterwiki-migration-runbook`](/docs/10-otterwiki-migration-runbook) | 2026-12-07 02:00 PM EST |

## Hardware Nodes & Infrastructure
*Physical node profiles, network services, cluster health, and infrastructure automation playbooks.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Node Deep-Dive: agx-orin | [`nodes/agx-orin`](/nodes/agx-orin) | 2026-12-07 01:42 PM EST |
| Node Deep-Dive: maynard-Z170N-Gaming-5 | [`nodes/maynard-z170n-gaming-5`](/nodes/maynard-z170n-gaming-5) | 2026-12-07 01:45 PM EST |
| Node Deep-Dive: orin-nano | [`nodes/orin-nano`](/nodes/orin-nano) | 2026-12-07 01:47 PM EST |
| Node Deep-Dive: pi4-worker-01 | [`nodes/pi4-worker-01`](/nodes/pi4-worker-01) | 2026-12-07 02:13 PM EST |
| Pi-hole Node | [`nodes/pihole-node`](/nodes/pihole-node) | 2026-12-07 02:40 PM EST |
| Pi-hole DNS & Network Services | [`services/pihole-dns`](/services/pihole-dns) | 2026-12-07 02:25 PM EST |
| Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale | [`services/caddy-and-tailscale`](/services/caddy-and-tailscale) | 2026-12-08 11:39 PM EST |
| Cluster Health & Monitoring | [`services/cluster-health-monitoring`](/services/cluster-health-monitoring) | 2026-12-07 02:27 PM EST |
| Cluster Operations & Monitoring Scripts | [`services/cluster-ops-scripts`](/services/cluster-ops-scripts) | 2026-12-07 03:21 PM EST |
| Appliance Node | [`services/appliance-node`](/services/appliance-node) | 2026-12-07 03:03 PM EST |
| Sandbox Node | [`services/sandbox-node`](/services/sandbox-node) | 2026-12-07 03:05 PM EST |
| AI Master Node | [`services/ai-master-node`](/services/ai-master-node) | 2026-12-07 03:01 PM EST |
| Infrastructure & Service Playbooks | [`playbooks/06-infrastructure-playbooks`](/playbooks/06-infrastructure-playbooks) | 2026-12-08 11:47 PM EST |
| Hardware & Node Provisioning Playbooks | [`playbooks/10-hardware-node-playbooks`](/playbooks/10-hardware-node-playbooks) | 2026-12-07 02:20 PM EST |
| Cluster Health & Monitoring Playbooks | [`playbooks/14-cluster-health-playbooks`](/playbooks/14-cluster-health-playbooks) | 2026-12-07 02:34 PM EST |
| Ansible Playbook Catalog | [`playbooks/09-ansible-playbook-catalog`](/playbooks/09-ansible-playbook-catalog) | 2026-12-08 11:28 PM EST |
| Ansible Playbook Reference – Full Catalog with Variables and Usage | [`playbooks/16-ansible-playbook-reference`](/playbooks/16-ansible-playbook-reference) | 2026-12-07 02:47 PM EST |
| Ansible Playbook Catalog Reference | [`playbooks/19-ansible-playbook-catalog-reference`](/playbooks/19-ansible-playbook-catalog-reference) | 2026-12-07 03:29 PM EST |
| Ansible Playbook Overview | [`playbooks/ansible-playbook-overview`](/playbooks/ansible-playbook-overview) | 2026-12-09 12:49 AM EST |

## AI, RAG & Data Pipeline
*Inference servers, RAG stack, data curation, training pipelines, and AI deployment playbooks.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Service Deep-Dive: 3-Tier llama-server Inference Backends | [`services/llama-inference-servers`](/services/llama-inference-servers) | 2026-12-07 01:40 PM EST |
| Service Deep-Dive: Qdrant Vector DB & raphael-rag | [`services/qdrant-rag`](/services/qdrant-rag) | 2026-12-09 12:24 AM EST |
| Raphael RAG Server | [`services/raphael-rag-server`](/services/raphael-rag-server) | 2026-12-07 02:11 PM EST |
| Tier-0 Router Service | [`services/tier0-router`](/services/tier0-router) | 2026-12-07 03:16 PM EST |
| Edge Inference & Vision Tools | [`services/edge-inference-tools`](/services/edge-inference-tools) | 2026-12-07 03:25 PM EST |
| Edge Inference Deployment Patterns | [`services/edge-inference-deployment`](/services/edge-inference-deployment) | 2026-12-09 12:35 AM EST |
| RAG Reference Curation Pipeline | [`services/curate-refs-pipeline`](/services/curate-refs-pipeline) | 2026-12-07 02:56 PM EST |
| SAGE Dataset Filtering & Finetuning Pipeline | [`services/sage-dataset-pipeline`](/services/sage-dataset-pipeline) | 2026-12-07 03:12 PM EST |
| SAGE Fine-Tune Runner | [`services/sage-finetune-runner`](/services/sage-finetune-runner) | 2026-12-09 12:41 AM EST |
| Pure SAGE Filter | [`services/filter-pure-sage`](/services/filter-pure-sage) | 2026-12-09 12:44 AM EST |
| Raphael Train – Fine-Tuning Orchestrator | [`services/raphael-train`](/services/raphael-train) | 2026-12-07 02:43 PM EST |
| Raphael Train & Nightly TTS Training Pipeline | [`services/raphael-train-pipeline`](/services/raphael-train-pipeline) | 2026-12-07 02:52 PM EST |
| Raphael Train Scripts & Fine-Tuning | [`services/raphael-train-scripts`](/services/raphael-train-scripts) | 2026-12-07 03:19 PM EST |
| Raphael Harvester Service | [`services/raphael-harvester`](/services/raphael-harvester) | 2026-12-07 02:38 PM EST |
| Raphael Harvester Pipeline – Data Collection and Curation Flow | [`services/raphael-harvester-pipeline`](/services/raphael-harvester-pipeline) | 2026-12-07 02:50 PM EST |
| AI & Model Deployment Playbooks | [`playbooks/05-ai-deployment-playbooks`](/playbooks/05-ai-deployment-playbooks) | 2026-12-08 11:57 PM EST |
| RAG Data Pipeline Playbooks | [`playbooks/11-rag-data-pipeline-playbooks`](/playbooks/11-rag-data-pipeline-playbooks) | 2026-12-07 02:22 PM EST |
| Tier-0 Router & Appliance Playbooks | [`playbooks/13-tier0-router-playbooks`](/playbooks/13-tier0-router-playbooks) | 2026-12-07 02:32 PM EST |
| Data Curation & Dataset Playbooks | [`playbooks/15-data-curation-playbooks`](/playbooks/15-data-curation-playbooks) | 2026-12-07 02:36 PM EST |
| Deployment Playbook Reference | [`playbooks/17-deployment-playbook-reference`](/playbooks/17-deployment-playbook-reference) | 2026-12-07 02:59 PM EST |

## Voice & TTS
*Speech-to-text, text-to-speech, voice migration, nightly training, and TTS deployment playbooks.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS) | [`services/voice-stt-tts`](/services/voice-stt-tts) | 2026-12-07 01:35 PM EST |
| TTS Adapter Server | [`services/tts-adapter-server`](/services/tts-adapter-server) | 2026-12-07 02:18 PM EST |
| Raphael Voice Pipeline – End-to-End Voice Orchestration | [`services/raphael-voice-pipeline`](/services/raphael-voice-pipeline) | 2026-12-07 02:45 PM EST |
| Autonomous Voice Optimizer | [`services/autonomous-voice-optimizer`](/services/autonomous-voice-optimizer) | 2026-12-07 02:16 PM EST |
| Nightly TTS Trainer Service | [`services/nightly-tts-trainer`](/services/nightly-tts-trainer) | 2026-12-07 03:14 PM EST |
| TTS Environment Inspector | [`services/inspect-tts-env`](/services/inspect-tts-env) | 2026-12-09 12:46 AM EST |
| TTS Training & Voice Model Playbooks | [`playbooks/07-tts-training-playbooks`](/playbooks/07-tts-training-playbooks) | 2026-12-07 02:02 PM EST |
| Node Migration & Offload Playbooks | [`playbooks/08-migration-playbooks`](/playbooks/08-migration-playbooks) | 2026-12-07 02:05 PM EST |
| Voice & TTS Migration Playbooks | [`playbooks/12-voice-migration-playbooks`](/playbooks/12-voice-migration-playbooks) | 2026-12-07 02:29 PM EST |
| TTS Deployment Playbooks | [`playbooks/18-tts-deployment-playbooks`](/playbooks/18-tts-deployment-playbooks) | 2026-12-07 03:07 PM EST |

## Wiki, Mapper & Lab Automation
*OtterWiki integration, Raphael Mapper subsystems, wiki automation, and lab-runner tooling.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Service Deep-Dive: OtterWiki & AST Repo Mapper | [`services/otterwiki-and-mapper`](/services/otterwiki-and-mapper) | 2026-12-08 11:55 PM EST |
| Raphael Mapper Service | [`services/raphael-mapper`](/services/raphael-mapper) | 2026-12-07 02:09 PM EST |
| Raphael Mapper Main Orchestrator | [`services/raphael-mapper-main`](/services/raphael-mapper-main) | 2026-12-09 12:38 AM EST |
| Raphael Mapper Contract & Orchestration | [`services/raphael-mapper-contract`](/services/raphael-mapper-contract) | 2026-12-07 03:10 PM EST |
| Raphael Mapper Parser Architecture | [`services/raphael-mapper-parsers`](/services/raphael-mapper-parsers) | 2026-12-07 02:54 PM EST |
| Raphael Mapper Details | [`services/raphael-mapper-details`](/services/raphael-mapper-details) | 2026-12-09 12:10 AM EST |
| Wiki Automation & Curation Tools | [`services/wiki-automation-tools`](/services/wiki-automation-tools) | 2026-12-07 03:23 PM EST |
| Lab Runner Tool Suite | [`tools/lab-runner-tools`](/tools/lab-runner-tools) | 2026-12-07 03:27 PM EST |

## Homelab Knowledge Index

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Node Deep-Dive: ai-master | [`nodes/ai-master`](/nodes/ai-master) | 2026-12-07 06:59 PM EST |
| Node Deep-Dive: pihole | [`nodes/pihole`](/nodes/pihole) | 2026-12-09 12:00 AM EST |
| Node Deep-Dive: sandbox | [`nodes/sandbox`](/nodes/sandbox) | 2026-12-09 12:03 AM EST |
| Node Deep-Dive: appliance | [`nodes/appliance`](/nodes/appliance) | 2026-12-09 12:06 AM EST |
| AI Master Node | [`services/ai-master`](/services/ai-master) | 2026-12-09 12:22 AM EST |
