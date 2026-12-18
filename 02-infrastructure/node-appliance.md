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
| Security | `openssl`, `sudo` |
| Filesystem | `dosfstools`, `e2fsprogs` |
| Dev tooling | `git`, `bash`, `curl`, `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Setup

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These are the foundational services required for remote management, graceful shutdown handling, and log visibility.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—running it repeatedly will converge the node to the defined state without side effects.

Key deployment steps:

1. **Package installation** — `community.general.apk` installs all baseline packages with `update_cache: true` to ensure the package index is fresh.
2. **Sudoers configuration** — `lineinfile` ensures the include directive exists; `copy` writes the drop-in file with `visudo -cf` validation to prevent syntax errors.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog`, setting `enabled: true` and `state: started`.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. When adding a service:

1. Select `appliance` as the node based on service requirements.
2. Verify port availability and memory budget.
3. Create the service directory (e.g., `/opt/<service>`).
4. Deploy service files using **OpenRC init scripts** (not systemd units), since the node does not run `systemd`.

### Drift & Status

The node's status in the profile shows `defined: active`, `detected: active`, and `drift: none`, confirming the live system matches the declared intent. No loaded models or registered services are present, keeping the node's role purely infrastructural.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` listens for events like power button presses. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the declared configuration (defined state) and the actual running state (detected state) on a node. |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. This node uses OpenRC; most others use systemd. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to systemd. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. The `appliance` node has a future role as a SeaweedFS volume server. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **Syslog** | The system logging facility. On Alpine with OpenRC, the `syslog` service collects and stores system messages. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:59 PM EST.*
