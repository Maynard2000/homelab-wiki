# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine within the homelab cluster. It fulfills a focused operational niche: providing essential infrastructure services—specifically DNS/DHCP resolution via `dnsmasq` and packet filtering via `iptables`—while maintaining a minimal footprint. The node is intentionally designed to be always-on and resource-efficient, making it ideal for foundational network tasks that demand high availability without heavy compute overhead.

Architecturally, the node diverges from the rest of the cluster in two key ways. First, it runs **Alpine Linux**, a security-oriented, minimal distribution that reduces attack surface and resource consumption. Second, it uses **OpenRC** as its init system rather than `systemd`, which is standard on the other nodes. This distinction requires separate service management workflows and is reflected in the Ansible automation.

The node is currently registered and active with no configuration drift. Its defined role is `diskless-alpine-node`, and it has a planned future role as a `seaweedfs-volume` node for distributed storage. No services are currently registered in the profile, though `dnsmasq` and `iptables` are installed and available for use.

---

## Configuration & Components

### Node Profile

| Property | Value |
|---|---|
| Hostname | `appliance` |
| Defined role | `diskless-alpine-node` |
| Future role | `seaweedfs-volume` |
| OS | Alpine Linux |
| Init system | OpenRC |
| Status | active, no drift |
| Registered services | none |

### Installed Packages

The `appliance.yml` Ansible playbook provisions the node using `community.general.apk` to install a curated set of baseline packages. These packages are grouped by function below:

| Category | Packages |
|---|---|
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Filesystem | `dosfstools`, `e2fsprogs` |
| Security | `openssl`, `sudo` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Utilities | `bash`, `curl`, `git` |

The Python tooling stack (`python3`, `py3-pip`, `py3-virtualenv`) is installed to support Ansible's own bootstrapping requirements on the target node, as Ansible needs a Python interpreter to execute modules remotely.

### Sudoers Configuration

The playbook enforces two critical sudoers rules:

1. **Includes directory:** Ensures `/etc/sudoers` contains `#includedir /etc/sudoers.d` so drop-in sudoers fragments are respected.
2. **Passwordless sudo:** Grants both the `maynard` user and the `wheel` group full passwordless sudo access via `/etc/sudoers.d/wheel`. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, SSH without TTY).

All sudoers files are validated with `visudo -cf %s` to prevent syntax errors from locking out access.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes three task groups in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure sudo access.
3. **OpenRC service enablement** — `ansible.builtin.service` enables and starts core services.

### OpenRC Services

Unlike the `systemd`-based nodes in the cluster, `appliance` manages services through OpenRC. The playbook enables and starts the following essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are managed via `ansible.builtin.service` with `enabled: true` and `state: started`, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood.

### Service Bringup

Per the cluster's Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), deploy secrets, and configure the service. However, since `appliance` uses OpenRC rather than `systemd`, any new service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. This is a critical distinction when extending the node's role.

### Future Role: SeaweedFS Volume

The node YAML declares a future role of `seaweedfs-volume`, indicating a planned expansion into distributed object storage. When this role is activated, it will require additional packages, a SeaweedFS volume server process, and likely persistent storage mounts—changes that will need to be reflected in both the `appliance.yml` playbook and the node's profile in `profile_infra.yaml`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep, and hardware events. The `acpid` daemon listens for these events. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the top-level domain. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IP** | Internet Protocol — the core protocol for network communication; IP addresses uniquely identify devices. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, serving the same role as `systemd` but with a different syntax and workflow. |
| **OS** | Operating System — the core software managing hardware and providing services to applications. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Sudo** | "Superuser Do" — allows permitted users to execute commands as root or another user. |
| **TTY** | Teletypewriter — in modern contexts, refers to a text-based terminal session. `!requiretty` allows sudo without an interactive terminal. |
| **YAML** | YAML Ain't Markup Language — a human-readable data serialization format used extensively in Ansible and configuration files. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:32 AM EST.*
