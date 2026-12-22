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
| Networking & security | `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl` |
| Shell & tooling | `bash`, `curl`, `git`, `sudo` |
| Python runtime | `python3`, `py3-pip`, `py3-virtualenv` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |

The Python toolchain (`python3`, `py3-pip`, `py3-virtualenv`) is installed to support Ansible's own bootstrapping requirements on the target node, as Alpine's minimal base image does not include Python by default.

### Privilege & Sudo Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` and `%wheel` members can execute any command as any user without a password.
- `requiretty` is disabled for `maynard`, allowing sudo from non-interactive sessions (e.g., Ansible SSH connections).

All sudoers files are validated with `visudo -cf` to prevent syntax errors that could lock out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which abstracts the init system. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the minimum services required for a manageable, observable node. Additional services like `dnsmasq` are installed but not yet enabled—reflecting the node's current state as provisioned but not yet carrying active infrastructure workloads.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` (root escalation). The playbook is idempotent—re-running it will not duplicate packages or sudoers entries.

**Execution flow:**

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — Ensures the include directory exists, then writes the wheel sudoers file.
3. **Service enablement** — Starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. When adding a service (e.g., activating `dnsmasq`), the standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Prepare the service directory (e.g., `/opt/<service>`).
3. Deploy service configuration and enable via OpenRC (`rc-service <name> enable && rc-service <name> start`).

Note that unlike systemd-based nodes, there is no `.service` unit file to write. OpenRC uses `/etc/init.d/` scripts and `rc-update` for service management.

### Ports & Network

No ports are currently registered in the node's profile. When `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before enabling, per the SOP pre-flight checklist.

### Future Role: SeaweedFS Volume

The node has a planned future role as a `seaweedfs-volume` node. This would involve deploying SeaweedFS volume server software to provide distributed object storage across the cluster. This role is tracked in the profile's `future` roles list and is excluded from drift calculations until actively deployed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (power button, lid close, etc.). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Known for its small footprint (~5 MB base image), making it ideal for containers and minimal appliances. |
| **Ansible** | An agentless automation tool that uses SSH and YAML playbooks to configure and manage systems. No daemon runs on the target node. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) to IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **DNSMASQ** | A lightweight, combined DHCP and DNS forwarder. Designed for small networks, it bundles both services into a single daemon with minimal configuration. |
| **Drift** | The difference between a node's *defined* state (what the operator intends) and its *detected* state (what is actually running). "No drift" means the node matches its declared configuration exactly. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files (YAML, HCL) rather than manual configuration. |
| **IPTables** | A user-space utility for configuring the Linux kernel packet filtering ruleset. Used for firewalling, NAT, and port forwarding. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Used here to enable automated Ansible execution. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. It manages system services and runlevels as an alternative to systemd. Services live in `/etc/init.d/`. |
| **SeaweedFS** | A distributed file system optimized for storing large amounts of small files. Designed for horizontal scaling with O(1) disk seeks. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. The homelab maintains SOPs for tasks like service bringup.

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:05 PM EST.*
