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
| Storage & FS | `dosfstools`, `e2fsprogs` |
| Dev & Scripting | `bash`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `curl` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo privileges. The `!requiretty` default is also set, allowing sudo from non-interactive sessions such as Ansible tasks.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` ensures the include directive exists; `copy` writes the drop-in sudoers file with validation via `visudo -cf`.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for deploying new services. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, since `appliance` runs OpenRC, any new service unit must be authored as an OpenRC init script rather than a `systemd` unit file. This is a critical distinction—playbooks that deploy `systemd` unit files (such as `deploy_mapper.yml`) will not work on this node without adaptation.

### Ports

No services are currently registered with defined ports in the node profile. When `dnsmasq` is activated, it will bind to the standard DNS port **53** (UDP/TCP) and DHCP port **67** (UDP). These should be verified as available before enabling the service, per the SOP pre-flight checklist.

### Drift Status

The node reports zero drift: `defined`, `detected`, and `future` statuses all read `active`, and no loaded models are tracked. The node is in a clean, stable state with no configuration divergence between intent and reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power events like sleep buttons and thermal alerts. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared intent. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system — the first process started at boot that manages all other services. This cluster uses `systemd` on most nodes but OpenRC on `appliance`. |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, serving the same role as `systemd` but with a different syntax and tooling. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **Sudoers** | The configuration file (and drop-in directory) that defines which users may run which commands as superuser. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, planned as a future role for this node. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:25 PM EST.*
