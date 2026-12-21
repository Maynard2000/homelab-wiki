# Master Hardware & Machine Inventory (Connected, Offline & Auto-Discovered)

## Purpose & Architecture

The Master Hardware & Machine Inventory serves as the single source of truth for every physical and virtual machine in the homelab. It tracks connected nodes, offline machines, and auto-discovered devices, providing a live operational picture that feeds into the Raphael control plane, Ansible automation, and the telemetry dashboard.

The inventory is not a static spreadsheet. It is a dynamic system composed of three layers:

1. **`inventory.json`** — the authoritative machine registry, updated by discovery scans and manual edits.
2. **`profile_infra.yaml`** — role assignments and infrastructure profiles that map hostnames to responsibilities.
3. **`hardware_inventory.py`** — a tool that reads `inventory.json`, probes hardware specs (NICs, block devices, CPU, RAM), and outputs structured summaries per node.

Together, these components ensure that every Ansible playbook, telemetry payload, and Raphael routing decision resolves addresses and capabilities dynamically rather than relying on hardcoded values.

## Configuration & Components

### Node Roles & Responsibilities

The current active node roster follows a tiered architecture:

| Node (`hostname`) | Role | Primary Responsibilities |
|:---|:---|:---|
| `ai-master` | Control Plane | Raphael control plane (`raphael-web`), Ansible controller (`~/homelab-iac`) |
| `orin-nano` | Sensory & RAG Hub | Fast triage router, STT/TTS, Qdrant + `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | Tier-1 Fast Tactician | Bare-metal GPU inference (`llama-server`) for fast code & ops tasks |
| `agx-orin` | Tier-2 Deep Strategist | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, vision/ML |

Each node's IP address is resolved via the variable pattern `${INVENTORY.<hostname>.ip}`, meaning no IP is ever hardcoded in playbooks or configuration files. This pattern is critical: if a machine's address changes, you update `inventory.json` once and every downstream consumer picks up the new value.

### Hardware Inventory Tool

The `hardware_inventory.py` tool (located at `lab-runner/tools/`) provides per-node hardware summaries. It reads from `inventory.json` and extracts:

- **Network interfaces** — NIC lines with MAC addresses and link speeds
- **Block devices** — SSD/HDD/eMMC details beyond the boot device
- **CPU and RAM** — core counts, model, and total memory

The tool accepts a `node` parameter (defaults to `"all"`) and a `refresh` flag to force re-discovery. If `inventory.json` is missing, it errors out and directs you to run `discover_nodes` first.

### Telemetry Integration

The `telemetry_payload.py` script consumes the inventory to build dashboard data. For each node it assembles:

- **Role badge** — defaults to "CONTROL PLANE" for the master, "WORKER" otherwise
- **Hardware status** — live probe results
- **Service status** — running service indicators
- **Headline metric** — a pill-style summary string (e.g., "Online", "Offline", "Tap Scan Nodes")
- **Specs and bars** — CPU, RAM, storage utilization bars for the UI

The payload includes an `updated_utc` timestamp from the inventory file, ensuring the dashboard always reflects the last known discovery state.

## Deployment & Wiring

### Discovery Workflow

The inventory lifecycle follows a simple flow:

1. **Run `discover_nodes`** — scans the network, populates or updates `inventory.json` with newly found machines, their IPs, MACs, and basic specs.
2. **Assign roles in `profile_infra.yaml`** — map discovered hostnames to their functional roles (Control Plane, Tier-1, Tier-2, etc.).
3. **Run `hardware_inventory.py`** — probe detailed hardware specs for any node or all nodes.
4. **Telemetry picks it up** — `telemetry_payload.py` reads the inventory and serves structured data to the dashboard.

### Key File Locations

| File | Purpose |
|:---|:---|
| `inventory.json` | Machine registry (IPs, MACs, specs) |
| `profile_infra.yaml` | Role-to-hostname mappings |
| `lab-runner/tools/hardware_inventory.py` | Hardware probe tool |
| `lab-runner/telemetry_payload.py` | Dashboard data builder |

### Ansible Integration

All Ansible playbooks reference nodes through the `${INVENTORY.<hostname>.ip}` variable pattern. This means:

- Adding a new machine requires only updating `inventory.json` and `profile_infra.yaml`
- No playbook edits are needed when IPs change
- The control plane (`ai-master`) runs Ansible from `~/homelab-iac` and resolves all targets dynamically

### Operational Notes

- The inventory supports both **connected** and **offline** states. Offline nodes remain in the registry with their last-known specs, flagged by the telemetry layer.
- Auto-discovered nodes appear with a "Tap Scan Nodes" headline until they are formally assigned a role.
- The `refresh` flag on `hardware_inventory.py` forces a re-probe, useful after hardware changes (new NIC, added storage).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **NIC** | Network Interface Card — the hardware component that provides network connectivity (Ethernet or Wi-Fi) |
| **NFS** | Network File System — a protocol allowing a machine to access files over the network as if they were local |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector store before generating a response |
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference |
| **eMMC** | Embedded MultiMediaCard — a type of flash storage commonly found in single-board computers like the Orin Nano |
| **SSD/HDD** | Solid State Drive / Hard Disk Drive — primary storage devices |
| **MAC** | Media Access Control address — a unique hardware identifier assigned to each network interface |
| **UTC** | Coordinated Universal Time — the global time standard used for timestamps |
| **Control Plane** | The central management node that orchestrates automation, routing, and monitoring across the lab |
| **Tier-1 / Tier-2** | Performance tiers for inference nodes — Tier-1 handles fast/quick tasks, Tier-2 handles deep/complex reasoning |
| **Telemetry** | Automated collection and reporting of metrics (CPU, services, status) from machines to a dashboard |
| **Playbook** | An Ansible automation script that defines configuration and deployment steps for one or more machines |
| **Vector Store (Qdrant)** | A specialized database optimized for storing and searching high-dimensional embeddings used in RAG systems |

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:22 AM EST.*
