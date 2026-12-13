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

The Grafana dashboard is a visualization tool that allows users to create custom dashboards to monitor and analyze the telemetry data. The dashboard is configured using a JSON file located at `/etc/homelab-telemetry/dashboard.json`.

#### Configuration Example

```json
{
  "dashboard": {
    "title": "Homelab Telemetry",
    "panels": [
      {
        "title": "CPU Usage",
        "type": "graph",
        "targets": [
          {
            "refId": "A",
            "expr": "cpu_usage"
          }
        ]
      },
      {
        "title": "Memory Usage",
        "type": "graph",
        "targets": [
          {
            "refId": "A",
            "expr": "memory_usage"
          }
        ]
      }
    ]
  }
}
```

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **Telemetry Daemon**: 5000 (HTTP)
- **SQLite Collector API**: 8080 (HTTP)
- **Grafana Dashboard**: 3000 (HTTP)

### Systemd

The `homelab-telemetry` service is managed using systemd. The service file is located at `/etc/systemd/system/homelab-telemetry.service`.

#### Service File Example

```ini
# /etc/systemd/system/homelab-telemetry.service
[Unit]
Description=Homelab Telemetry Service
After=network.target

[Service]
User=homelab-telemetry
Group=homelab-telemetry
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-telemetry-daemon
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

The `homelab-telemetry` project includes Ansible playbooks to automate the deployment and configuration of the telemetry components.

#### Playbook Example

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
        src: /path/to/config.yaml
        dest: /etc/homelab-telemetry/config.yaml
      notify: restart homelab-telemetry

    - name: Copy API configuration files
      copy:
        src: /path/to/api.yaml
        dest: /etc/homelab-telemetry/api.yaml
      notify: restart homelab-telemetry

    - name: Copy dashboard configuration files
      copy:
        src: /path/to/dashboard.json
        dest: /etc/homelab-telemetry/dashboard.json
      notify: restart homelab-telemetry

  handlers:
    - name: restart homelab-telemetry
      systemd:
        name: homelab-telemetry
        state: restarted
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **API**: Application Programming Interface - A set of rules and protocols for building and interacting with software applications.
- **Grafana**: An open-source platform for monitoring and observability, providing a unified interface for creating, managing, and sharing dashboards.
- **SQLite**: A C-language library that implements a small, fast, self-contained, high-reliability, full-featured, SQL database engine.
- **YAML**: YAML Ain't Markup Language - A human-readable data serialization standard for all programming languages.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:23 AM EST.*
