# Service Deep-Dive: OtterWiki

## 1. What Is Installed and Configured

OtterWiki is a lightweight, self-hosted Markdown wiki running as a Docker container on the **orin-nano** node. It serves the homelab's internal knowledge base at `http://wiki.home` on port **8080**. The entire stack is managed through the Ansible playbook `otterwiki.yml` in the `homelab-iac` repository and uses a bind-mounted directory for persistent data storage.

| Attribute | Value |
|---|---|
| **Service** | OtterWiki (`redimp/otterwiki:2`) |
| **Host node** | `orin-nano` |
| **URL** | `http://wiki.home` |
| **Port** | 8080 (host) → 80 (container) |
| **Data directory** | `/opt/otterwiki/app-data` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Ansible playbook** | `homelab-iac/playbooks/otterwiki.yml` |
| **Container user/group** | UID 1000 / GID 1000 (`maynard`) |
| **Directory permissions** | `2775` (setgid, owner+group rwx) |
| **Restart policy** | `unless-stopped` |
| **Timezone** | `America/New_York` |

---

## 2. What Each Component Does in Plain English

### OtterWiki Container

OtterWiki is a Markdown-based wiki engine. It stores all pages as files in a Git-backed repository inside the container at `/app-data/repository`. When you write or edit a page through the web UI (or via the `wiki_write` tool), changes are auto-committed to that repository. This gives you version history, easy backups, and human-readable content on disk.

### Docker Compose Stack

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will bring it back after a reboot or crash without manual intervention.

### Ansible Playbook (`otterwiki.yml`)

The playbook handles the full lifecycle on `orin-nano`:

- **Installs** `docker-compose-v2` via apt if missing.
- **Creates** `/opt/otterwiki` and `/opt/otterwiki/app-data` with ownership set to `maynard` and mode `2775` (setgid ensures new files inherit the group).
- **Deploys** the `docker-compose.yml` file with the full service definition.
- **Ensures** the Docker systemd service is enabled and running.
- **Brings up** the stack with `docker compose up -d --remove-orphans`.
- **Enforces ownership** recursively on `app-data` after startup.
- A **handler** (`Recreate OtterWiki container`) fires `--force-recreate` whenever the compose file changes, ensuring config drift is corrected automatically.

### RAG Integration (`sync_rag.py`)

OtterWiki is wired into the lab's Retrieval-Augmented Generation pipeline. The `sync_rag.py` script in `lab-runner` collects wiki documents by SSHing into the wiki host, fetching page content as JSON, and redacting secrets before indexing. These documents are pushed into **Qdrant** (the vector database) so that Raphael's AI tools can search the wiki content during conversations. Recent commits (`aafa184`, `dfe0085`) ensure OtterWiki is included in every incremental sync and that deleted document paths are properly propagated to keep the index clean.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
User/AI → http://wiki.home:8080 → Docker (port 80) → OtterWiki app
                                                          ↓
                                              /app-data/repository (Git-backed)
                                                          ↓ (bind mount)
                                              /opt/otterwiki/app-data (host disk)
                                                          ↓ (rsync/SSH)
                                              sync_rag.py → Qdrant vector index
```

### Port and Network Wiring

- **Pi-hole** on the network resolves `wiki.home` to `orin-nano`'s IP address. The `pihole.yml` playbook references the upstream IP, so any node migration requires updating that entry.
- Port **8080** on the host is forwarded to port **80** inside the container. No reverse proxy is needed for local access; Tailscale or direct LAN access hits port 8080.

### Migration Procedure

The runbook (`migrate-otterwiki.md`) defines a four-step process for moving OtterWiki to a new node:

1. **Stop** the container on the source node with `docker-compose down`.
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve UIDs and permissions.
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff`.
4. **Verify** that `http://wiki.home` loads correctly before cleaning up the old host.

### systemd and Process Management

OtterWiki itself runs inside Docker, so there is no dedicated systemd unit for the wiki process. Instead, the **Docker daemon** (`docker.service`) is the systemd unit that must be enabled. Docker's `unless-stopped` restart policy handles container lifecycle. The Ansible playbook explicitly ensures `docker.service` is `enabled: true` and `state: started` before bringing up the compose stack.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | OtterWiki content is indexed into Qdrant so Raphael can search wiki pages during AI conversations. |
| **IaC** | Infrastructure as Code | The entire OtterWiki deployment is defined in an Ansible playbook—no manual setup. |
| **UID/GID** | User ID / Group ID | The container runs as UID 1000 (`maynard`) to match host file ownership. |
| **setgid** | Set Group ID (mode `2775`) | Ensures all new files in `app-data` inherit the `maynard` group automatically. |
| **rsync** | Remote Sync | Used during migrations to copy wiki data between nodes while preserving permissions. |
| **DNS** | Domain Name System | Pi-hole resolves `wiki.home` to the correct node IP. |
| **SSH** | Secure Shell | `sync_rag.py` uses SSH to fetch wiki content from the remote host. |
| **API** | Application Programming Interface | OtterWiki exposes a web interface; `sync_rag.py` consumes its content programmatically. |
| **KV** | Key-Value | Qdrant stores document embeddings as key-value pairs for fast vector lookup. |
| **TTL** | Time To Live | DNS TTL in Pi-hole affects how quickly `wiki.home` resolves to a new IP after migration. |
| **YAML** | Yet Another Markup Language | Both the Ansible playbook and Docker Compose file use YAML syntax for configuration. |
| **APT** | Advanced Package Tool | Debian's package manager, used to install `docker-compose-v2`. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:42 PM EST.*
