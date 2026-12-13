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
  url: http://grafana.example.com
  username: admin
  password: admin
```

## Deployment/Wiring

### Ports

- **Telemetry Daemon**: Listens on port 5000 for incoming data.
- **SQLite Collector API**: Listens on port 8000 for incoming requests.
- **Grafana Dashboard**: Listens on port 3000 for incoming web traffic.

### systemd

To manage the services, you can use `systemd`. Below are the service files for each component.

#### Telemetry Daemon

```ini
# /etc/systemd/system/homelab-telemetry.service
[Unit]
Description=Homelab Telemetry Daemon
After=network.target

[Service]
User=homelab
Group=homelab
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-telemetry.py
Restart=always

[Install]
WantedBy=multi-user.target
```

#### SQLite Collector API

```ini
# /etc/systemd/system/homelab-telemetry-api.service
[Unit]
Description=Homelab Telemetry API
After=network.target

[Service]
User=homelab
Group=homelab
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-telemetry-api.py
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Grafana Dashboard

```ini
# /etc/systemd/system/homelab-grafana.service
[Unit]
Description=Homelab Grafana Dashboard
After=network.target

[Service]
User=homelab
Group=homelab
ExecStart=/usr/bin/grafana-server --config=/etc/grafana/grafana.ini
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

To automate the deployment and configuration, you can use Ansible playbooks. Below is an example playbook.

```yaml
# /etc/ansible/playbooks/homelab-telemetry.yml
---
- name: Deploy homelab telemetry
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
        src: /etc/homelab-telemetry/
        dest: /etc/homelab-telemetry/
        owner: homelab
        group: homelab
        mode: '0644'

    - name: Start and enable services
      systemd:
        name: "{{ item }}"
        state: started
        enabled: yes
      loop:
        - homelab-telemetry
        - homelab-telemetry-api
        - homelab-grafana
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **API**: Application Programming Interface - A set of rules and protocols for building and interacting with software applications.
- **Grafana**: An open-source platform for monitoring and observability. It allows users to create custom dashboards to visualize and analyze data.
- **SQLite**: A C-language library that provides a lightweight disk-based database that doesn’t require a separate server process and allows accessing the database using a nonstandard variant of the SQL query language.
- **systemd**: A system and service manager for Linux operating systems. It is designed to replace the traditional SysV init system and provide a more flexible and powerful system initialization and management system.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:17 PM EST.*
