# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project aims to provide a lightweight, scalable solution for collecting and visualizing telemetry data from various components in a homelab environment. This data can be used to optimize AI workloads, monitor system health, and gain insights into resource usage.

### Architecture Overview

The architecture consists of three main components:

1. **Telemetry Daemon**: A lightweight Python service that collects telemetry data from various sources in the homelab.
2. **SQLite Collector API**: A RESTful API that stores the collected telemetry data in an SQLite database.
3. **Grafana Dashboard**: A visualization tool that allows users to create custom dashboards to monitor and analyze the telemetry data.

## Configuration & Components

### Telemetry Daemon

The telemetry daemon is a Python service that collects data from various sources such as CPU usage, memory usage, disk I/O, and network statistics. The daemon is configured using a YAML file located at `/etc/homelab-telemetry/config.yaml`.

#### Configuration Example

```yaml
# /etc/homelab-telemetry/config.yaml
sources:
  - name: cpu
    interval: 10
  - name: memory
    interval: 10
  - name: disk
    interval: 60
  - name: network
    interval: 60
```

### SQLite Collector API

The SQLite collector API is a RESTful service that stores the collected telemetry data in an SQLite database. The API is configured using a YAML file located at `/etc/homelab-telemetry/api.yaml`.

#### Configuration Example

```yaml
# /etc/homelab-telemetry/api.yaml
database:
  path: /var/lib/homelab-telemetry/telemetry.db
```

### Grafana Dashboard

The Grafana dashboard is a visualization tool that allows users to create custom dashboards to monitor and analyze the telemetry data. The dashboard is configured using a YAML file located at `/etc/homelab-telemetry/dashboard.yaml`.

#### Configuration Example

```yaml
# /etc/homelab-telemetry/dashboard.yaml
dashboards:
  - name: CPU Usage
    panels:
      - name: CPU Load
        type: graph
        query: SELECT cpu_load FROM telemetry WHERE source = 'cpu'
  - name: Memory Usage
    panels:
      - name: Memory Usage
        type: graph
        query: SELECT memory_usage FROM telemetry WHERE source = 'memory'
```

## Deployment/Wiring

### Ports

- **Telemetry Daemon**: Exposes no ports directly.
- **SQLite Collector API**: Runs on port `5000`.
- **Grafana Dashboard**: Runs on port `3000`.

### systemd

The `homelab-telemetry` components are managed using systemd services.

#### Telemetry Daemon Service

```ini
# /etc/systemd/system/homelab-telemetry.service
[Unit]
Description=Homelab Telemetry Daemon
After=network.target

[Service]
User=homelab-telemetry
Group=homelab-telemetry
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-telemetry-daemon
Restart=always

[Install]
WantedBy=multi-user.target
```

#### SQLite Collector API Service

```ini
# /etc/systemd/system/homelab-telemetry-api.service
[Unit]
Description=Homelab Telemetry SQLite Collector API
After=network.target

[Service]
User=homelab-telemetry
Group=homelab-telemetry
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-telemetry-api
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Grafana Dashboard Service

```ini
# /etc/systemd/system/homelab-telemetry-dashboard.service
[Unit]
Description=Homelab Telemetry Grafana Dashboard
After=network.target

[Service]
User=homelab-telemetry
Group=homelab-telemetry
ExecStart=/usr/bin/grafana-server --config=/etc/grafana/grafana.ini
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

Ansible playbooks can be used to automate the deployment and configuration of the `homelab-telemetry` components.

#### Deployment Playbook

```yaml
# deploy.yml
---
- name: Deploy homelab-telemetry
  hosts: homelab
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
          - sqlite3
          - grafana
        state: present

    - name: Copy configuration files
      copy:
        src: /path/to/config/files
        dest: /etc/homelab-telemetry

    - name: Install homelab-telemetry daemon
      pip:
        name: homelab-telemetry-daemon
        state: present

    - name: Install homelab-telemetry API
      pip:
        name: homelab-telemetry-api
        state: present

    - name: Start and enable homelab-telemetry services
      systemd:
        name: homelab-telemetry-daemon
        state: started
        enabled: yes
      systemd:
        name: homelab-telemetry-api
        state: started
        enabled: yes
      systemd:
        name: homelab-telemetry-dashboard
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **API**: Application Programming Interface - A set of rules and protocols for building and interacting with software applications.
- **Grafana**: An open-source platform for monitoring and observability, providing tools for creating and managing dashboards.
- **SQLite**: A C-language library that provides a lightweight disk-based database that doesn’t require a separate server process and allows accessing the database using a nonstandard variant of the SQL query language.
- **YAML**: YAML Ain't Markup Language - A human-readable data serialization standard for all programming languages.
- **systemd**: A system and service manager for Linux operating systems. It is designed to replace the traditional SysV init system and is used to manage the startup and running of services on a Linux system.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:10 PM EST.*
