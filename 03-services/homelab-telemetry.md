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

The Grafana dashboard is a visualization tool that allows users to create custom dashboards to monitor and analyze the telemetry data. The dashboard is configured using a YAML file located at `/etc/homelab-telemetry/grafana.yaml`.

#### Configuration Example

```yaml
# /etc/homelab-telemetry/grafana.yaml
dashboard:
  title: Homelab Telemetry
  panels:
    - title: CPU Usage
      type: graph
      targets:
        - query: cpu_usage
    - title: Memory Usage
      type: graph
      targets:
        - query: memory_usage
```

## Deployment/Wiring

### Ports

- **Telemetry Daemon**: Exposes no ports directly.
- **SQLite Collector API**: Runs on port `5000`.
- **Grafana Dashboard**: Runs on port `3000`.

### systemd

The `homelab-telemetry` project includes systemd service files to manage the deployment and operation of the components.

#### Telemetry Daemon Service

```ini
# /etc/systemd/system/homelab-telemetry.service
[Unit]
Description=Homelab Telemetry Daemon
After=network.target

[Service]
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
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-telemetry-api
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Grafana Dashboard Service

```ini
# /etc/systemd/system/homelab-telemetry-grafana.service
[Unit]
Description=Homelab Telemetry Grafana Dashboard
After=network.target

[Service]
ExecStart=/usr/bin/grafana-server --config=/etc/grafana/grafana.ini
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

The `homelab-telemetry` project includes Ansible playbooks to automate the deployment and configuration of the components.

#### Deployment Playbook

```yaml
# /usr/local/share/ansible/playbooks/deploy_homelab_telemetry.yml
---
- name: Deploy Homelab Telemetry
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

    - name: Install Python packages
      pip:
        name:
          - homelab-telemetry-daemon
          - homelab-telemetry-api
        state: present

    - name: Start and enable services
      systemd:
        name: "{{ item }}"
        state: started
        enabled: yes
      loop:
        - homelab-telemetry-daemon
        - homelab-telemetry-api
        - homelab-telemetry-grafana
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **API**: Application Programming Interface - A set of rules and protocols for building and interacting with software applications.
- **CPU**: Central Processing Unit - The primary processor in a computer that executes instructions and performs calculations.
- **Grafana**: An open-source platform for monitoring and observability, providing a unified interface for visualizing metrics, logs, and traces.
- **HTTP**: Hypertext Transfer Protocol - A protocol for transferring data over the World Wide Web.
- **JSON**: JavaScript Object Notation - A lightweight data-interchange format that is easy for humans to read and write and easy for machines to parse and generate.
- **REST**: Representational State Transfer - A software architectural style that uses standard HTTP methods to manipulate resources.
- **SQL**: Structured Query Language - A programming language used for managing and manipulating relational databases.
- **SQLite**: A C-language library that implements a small, fast, self-contained, high-reliability, full-featured, public-domain SQL database engine.
- **YAML**: YAML Ain't Markup Language - A human-readable data serialization standard for all programming languages.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:29 AM EST.*
