# Raphael Tool Registry

## Overview

The Raphael Tool Registry is a comprehensive collection of tools designed to automate and streamline various tasks within a homelab environment. These tools are essential for managing infrastructure, automating routine tasks, and enhancing the overall efficiency of the homelab. Below, we will explore the installed/configured tools, their functions, and how they are deployed and wired together.

## Installed/Configured Tools

1. **audit_node.py** - Performs a safe read-only baseline and disk audit on a target node.
2. **check_docker.py** - Checks the status of Docker service and lists running containers.
3. **cluster_health.py** - Runs a fast, role-aware health check across all cluster nodes.
4. **cluster_temps.py** - Reports CPU and GPU temperatures across all discovered cluster nodes.
5. **cluster_uptime.py** - Reports uptime and 1-minute load average across all nodes.
6. **create_tool.py** - Drafts a read-only homelab tool and stages it for approval.
7. **curate_wiki.py** - Manages the curation of the wiki.
8. **discover_nodes.py** - Scans the local LAN and known inventory IPs to discover SSH-accessible cluster nodes.
9. **fetch_url.py** - Fetches and extracts readable plain text from a specific URL.
10. **git_sync.py** - Stages, commits, and pushes changes in an allowed local repo.
11. **grep_repo.py** - Regex searches across specified repositories.
12. **hardware_inventory.py** - Reads saved hardware specs or re-probes live over SSH.
13. **rag_search.py** - Performs semantic vector search across homelab-iac playbooks/docs and OtterWiki.
14. **read_file.py** - Reads a local text/Markdown/YAML/Python file.
15. **read_inventory.py** - Lists all known cluster machines and their details.
16. **remember_fact.py** - Stages a learned behavioral inference or preference.
17. **repo_map.py** - Inspects the full file list, Python AST functions/routes, web contracts, and YAML/JSON config keys of a local repository.
18. **restart_service.py** - Restarts an allowlisted service.
19. **save_skill.py** - Appends a validated multi-step runbook or workflow to SKILLS.md.
20. **scout_and_surgery.py** - Maps a repository, scouts target line ranges, drafts verified multi-file patches, and stages a unified diff.
21. **search_history.py** - Searches past non-deleted chat threads for prior decisions, commands, or topics.
22. **stage_netboot.py** - Stages netboot configurations.
23. **sync_rag.py** - Rebuilds or incrementally updates the Qdrant RAG index.
24. **vision_analyze.py** - Analyzes a local image, terminal screenshot, or technical diagram.
25. **web_search.py** - Searches the public web for up-to-date documentation, releases, or troubleshooting info.
26. **wiki_manage.py** - Manages Markdown pages in the wiki.
27. **wiki_read.py** - Reads Markdown pages in the wiki.
28. **wiki_search.py** - Performs keyword search across all .md pages in the wiki.
29. **wiki_write.py** - Creates or updates a Markdown page in the wiki.

## What Each Service/Component Does

1. **audit_node.py** - Provides a comprehensive audit of a node's hardware and software status.
2. **check_docker.py** - Ensures Docker is running and lists all active containers.
3. **cluster_health.py** - Checks the health of all nodes in the cluster.
4. **cluster_temps.py** - Reports the temperature of CPUs and GPUs.
5. **cluster_uptime.py** - Reports the uptime and load average of all nodes.
6. **create_tool.py** - Facilitates the creation of new tools.
7. **curate_wiki.py** - Manages the wiki content.
8. **discover_nodes.py** - Discovers new nodes in the network and updates the inventory.
9. **fetch_url.py** - Fetches and processes web content.
10. **git_sync.py** - Manages Git repositories.
11. **grep_repo.py** - Searches for patterns in repository files.
12. **hardware_inventory.py** - Provides detailed hardware information.
13. **rag_search.py** - Searches for information using semantic vector search.
14. **read_file.py** - Reads local files.
15. **read_inventory.py** - Lists all nodes in the inventory.
16. **remember_fact.py** - Records new facts or preferences.
17. **repo_map.py** - Maps repository contents.
18. **restart_service.py** - Restarts specified services.
19. **save_skill.py** - Saves new runbooks or workflows.
20. **scout_and_surgery.py** - Automates code changes in repositories.
21. **search_history.py** - Searches chat history.
22. **stage_netboot.py** - Prepares netboot configurations.
23. **sync_rag.py** - Updates the RAG index.
24. **vision_analyze.py** - Analyzes images and diagrams.
25. **web_search.py** - Searches the web for information.
26. **wiki_manage.py** - Manages wiki pages.
27. **wiki_read.py** - Reads wiki pages.
28. **wiki_search.py** - Searches the wiki.
29. **wiki_write.py** - Writes to wiki pages.

## How It Is Deployed and Wired Together

### Deployment

1. **Ansible Playbooks**:
   - **deploy_mapper.yml**: Deploys the Raphael AST Repo & Web Contract Mapper on the `orin-nano` host.
   - **deploy_raphael_tts_ubuntu.yml**: Installs system dependencies like `ffmpeg`.

2. **Systemd Units**:
   - Each tool is managed as a systemd service to ensure it runs on boot and can be controlled via systemctl commands.

3. **Python Virtual Environment**:
   - A virtual environment is created for each tool to manage dependencies.

### Data Flows

1. **discover_nodes.py**:
   - Scans the network and updates `inventory.json` and `inventory.md`.
   - Preserves offline node metadata.

2. **git_sync.py**:
   - Stages, commits, and pushes changes to allowed repositories (`raphael` or `homelab-iac`).

3. **sync_rag.py**:
   - Rebuilds or updates the Qdrant RAG index from canonical Git files.

4. **wiki_manage.py**:
   - Manages Markdown pages in the wiki, including moving, renaming, or deleting pages.

5. **wiki_search.py**:
   - Searches the wiki for matching snippets.

6. **wiki_write.py**:
   - Creates or updates Markdown pages in the wiki and commits them to Git.

### Ports and Systemd Units

- **Service Port**: `8003` for the Raphael AST Repo & Web Contract Mapper.
- **Systemd Units**: Each tool has a corresponding systemd unit file for management.

### Example: Deploying `discover_nodes.py`

1. **Ansible Task**:
   - Ensures the service system user exists.
   - Creates the installation directory.
   - Creates a Python virtual environment.

2. **Systemd Unit**:
   - The `discover_nodes.py` script is run as a systemd service.
   - The service file is located in `/etc/systemd/system/raphael-discover-nodes.service`.

3. **Data Flow**:
   - The script scans the network and updates `inventory.json` and `inventory.md`.
   - The updated files are stored in `/opt/raphael-mapper/data`.

## Conclusion

The Raphael Tool Registry provides a robust set of tools to manage and automate tasks within a homelab environment. Each tool is designed to perform specific functions, and they are deployed and managed using Ansible playbooks and systemd units. The data flows between tools ensure seamless integration and efficient operation of the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:07 PM EST.*
