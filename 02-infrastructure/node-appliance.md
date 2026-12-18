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
| Dev tooling | `git`, `bash`, `curl` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, with validation via `visudo -cf`.

### OpenRC Services

Because the node uses OpenRC rather than `systemd`, service management is handled through the `ansible.builtin.service` module. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned exclusively through the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in a linear sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers setup** — ensures the `includedir` directive exists, then writes the `/etc/sudoers.d/wheel` file with passwordless sudo rules for `maynard` and `%wheel`.
3. **Service enablement** — loops over `sshd`, `acpid`, and `syslog`, enabling and starting each via OpenRC.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units, which are used on other nodes).

### Ports & Network

No services are currently registered in the node profile with defined ports. The `dnsmasq` service, once activated, will bind to standard DNS ports (53/UDP, 53/TCP) and DHCP (67/UDP). Port availability should be verified before enabling any network-facing service, per the SOP pre-flight checklist.

### Drift & State

The node's status is clean: `defined: active`, `detected: active`, `drift: none`. No loaded models or running services are detected beyond the baseline OpenRC services. The future `seaweedfs-volume` role is planned but excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep states, and hardware events. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux, invoked here via the `community.general.apk` Ansible module. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | The difference between the defined (intended) configuration and the detected (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, as opposed to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, step-by-step process for performing routine operations. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, planned as a future role for this node. |
| **Sudoers** | The configuration file(s) that control which users can run commands as superuser (root) and how. |
| **TLP** | *(not used here, but common in homelab docs)* — Top Level Protocol or similar; not applicable to this node. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:45 PM EST.*
