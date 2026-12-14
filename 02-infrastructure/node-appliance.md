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
| System / Shell | `bash`, `sudo`, `acpid`, `syslog` |
| Disk & FS tools | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security & Dev | `openssl`, `git`, `curl` |

### Privilege Configuration

The playbook configures passwordless `sudo` for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive so drop-in files are honored. The sudoers file is validated with `visudo -cf` on every write to prevent syntax errors from locking out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management relies on the `ansible.builtin.service` module targeting OpenRC init scripts. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook in the `homelab-iac` repository. Key characteristics:

- **Target host:** `appliance` (resolved from the cluster inventory)
- **Privilege escalation:** `become: true` (runs as root)
- **Package manager:** `community.general.apk` (Alpine's native package manager)
- **User context:** `maynard` is the primary operator account

The playbook is idempotent—re-running it will not duplicate packages or sudoers entries.

### Service Bringup

Per the cluster's Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select `appliance` from the inventory based on resource requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units).
4. Enable and start the service via OpenRC.

### Port & Network Notes

No services are currently registered in the node's profile with defined ports. When `dnsmasq` is activated, it will bind to the standard DNS port (53) and DHCP port (67/68). Port availability should be verified before enabling these services, per the SOP pre-flight checklist.

### Drift & State

The node's status is clean: `defined: active`, `detected: active`, `drift: none`. The `loaded_models` list is empty, confirming no ML workloads are running. The future `seaweedfs-volume` role is planned but not yet implemented and is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management and hardware event reporting. |
| **APK** | Alpine Package Keeper—Alpine Linux's lightweight package manager. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System—translates domain names (e.g., `example.com`) to IP addresses. |
| **Drift** | The difference between a node's defined (intended) state and its detected (actual) state. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a host, including the top-level domain. |
| **Init system** | The first process started at boot that manages all other processes. Alpine uses OpenRC; most other cluster nodes use systemd. |
| **IaC** | Infrastructure as Code—managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IP** | Internet Protocol—addressing system used to identify and communicate with devices on a network. |
| **iptables** | User-space utility for configuring Linux kernel packet filtering rules (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd. |
| **SOP** | Standard Operating Procedure—a documented, repeatable process for completing a task. |
| **SSH** | Secure Shell—cryptographic protocol for secure remote terminal access to a machine. |
| **sudo** | Superuser Do—allows permitted users to execute commands with elevated (root) privileges. |
| **Syslog** | System logging standard and daemon for collecting and storing log messages on Linux. |
| **VRAM** | Video RAM—memory on a GPU, relevant for ML inference workloads (not applicable to this node). |
| **wheel** | A Unix group name conventionally granted administrative/sudo privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:27 AM EST.*
