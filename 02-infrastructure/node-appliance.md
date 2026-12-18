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
| Storage/FS | `dosfstools`, `e2fsprogs` |
| Dev/Scripting | `bash`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `curl` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and creates a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo privileges. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which abstracts the init system. The following core services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook in the `homelab-iac` repository. Key characteristics:

- **Target host:** `appliance` (resolved from the Ansible inventory)
- **Privilege escalation:** `become: true` (runs as root)
- **Package manager:** `community.general.apk` (Alpine's native package manager)
- **Tasks:** Package installation, sudoers configuration, OpenRC service enablement

The playbook is idempotent—re-running it will not duplicate packages or overwrite existing sudoers rules.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. Select the node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).
4. Enable and start the service via OpenRC.

### Port & Network Notes

No services are currently registered in the node's profile with defined ports. When `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before enabling any network-facing service, per the SOP pre-flight checklist.

### Drift Monitoring

The node's status is tracked in `profile_infra.yaml` with three-state semantics:

| State | Value |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

The node is fully converged—its observed state matches the operator-defined intent with no discrepancies.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management and hardware event handling. |
| **APK** | Alpine Package Keeper—Alpine Linux's lightweight package manager. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System—translates domain names (e.g., `example.com`) to IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a specific host. |
| **Init system** | The first process started at boot that manages all other processes (e.g., `systemd`, `OpenRC`). |
| **IP** | Internet Protocol—addressing and routing standard for network communications. |
| **IPtables** | Linux user-space utility for configuring kernel-level packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure—a documented, repeatable process for completing a task. |
| **SSH / SSHD** | Secure Shell (protocol) / SSH Daemon (server software)—encrypted remote terminal access. |
| **Syslog** | System logging standard and daemon for collecting and storing log messages. |
| **TTL** | Time To Live—how long a DNS record is cached before re-querying. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:03 AM EST.*
