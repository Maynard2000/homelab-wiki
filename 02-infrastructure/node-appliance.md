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
| System utilities | `bash`, `curl`, `git`, `sudo`, `openssl` |
| Disk/filesystem | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo rights. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management follows the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three essential services at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs three categories of work:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers hardening** — ensures the sudoers drop-in directory exists and writes the `wheel` policy file.
3. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. Select `appliance` as the target node.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` and `iptables` packages are installed but not yet configured as managed services in the profile. When activated, `dnsmasq` would typically bind to port **53** (DNS) and optionally **67/68** (DHCP).

### Drift Status

The node reports **zero drift**: defined, detected, and future states all align as `active`. No models are loaded. The node is stable and ready for service expansion.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **dnsmasq** | A lightweight, combined DNS forwarder and DHCP server. Often used in small networks and homelabs. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means the node matches its configuration exactly. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, managed via `rc-service` and `rc-update` commands. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `seaweedfs-volume` future role indicates this node may host storage volumes. |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as which user, typically as root. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:09 AM EST.*
