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
| Networking & Security | `dnsmasq`, `iptables`, `openssl`, `openssh`, `openssh-client` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Disk & Filesystem | `dosfstools`, `e2fsprogs` |
| System & Dev | `bash`, `curl`, `git`, `sudo` |

### Privilege & Sudo Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file at `/etc/sudoers.d/wheel` with mode `0440`. It also ensures the main `/etc/sudoers` file includes the `#includedir /etc/sudoers.d` directive, validated via `visudo -cf`.

### OpenRC Services

Because this node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module (which delegates to OpenRC on Alpine). The following core services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes three task groups in sequence:

1. **Package Installation** — Uses `community.general.apk` to install all baseline packages with `update_cache: true` to ensure the package index is fresh.
2. **Sudo Configuration** — Ensures `/etc/sudoers` includes the drop-in directory and writes the `wheel` sudoers file with `!requiretty` and `NOPASSWD: ALL` rules.
3. **Service Enablement** — Loops over `sshd`, `acpid`, and `syslog`, enabling and starting each via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for deploying new services. The standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units, which are used on other cluster nodes).

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` service, once activated, will bind to the standard DNS port **53** (UDP/TCP), and `iptables` operates at the kernel netfilter layer without binding a user-space port.

### Drift Status

The node shows **zero drift**: defined, detected, and future states are all `active`. The detected role matches the defined role (`diskless-alpine-node`), confirming the node is operating exactly as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep states, and hardware events. The `acpid` daemon listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Known for its small footprint, making it ideal for containers and minimal appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. No agent is required on target nodes. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses and network configuration to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. `dnsmasq` provides lightweight DNS and DHCP in a single package. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Commonly used in small networks and homelabs for name resolution and address assignment. |
| **Drift** | The difference between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means the node matches its configuration exactly. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (netfilter). Used for firewalling, NAT, and traffic shaping. |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without being prompted for a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other distributions. It manages system services and boot processes as an alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a planned future role as a `seaweedfs-volume` server. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for performing routine operations consistently. |
| **SSH / SSHD** | Secure Shell — a protocol for secure remote login. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Systemd** | The init system and service manager used by most mainstream Linux distributions (Debian, Fedora, etc.). The homelab's other nodes use `systemd`; `appliance` uses OpenRC instead. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., DNS, DHCP). |
| **Wheel Group** | A Unix group traditionally granted administrative (sudo) privileges. On this node, all `wheel` members have passwordless sudo access. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:24 PM EST.*
