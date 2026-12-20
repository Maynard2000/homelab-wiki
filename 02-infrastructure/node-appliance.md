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
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user for passwordless sudo access, consistent with the homelab-wide convention. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo rights. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, SSH scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These are the foundational services required for remote management, power management, and log visibility on a headless appliance.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—running it repeatedly will converge the node to the desired state without side effects.

**Key deployment steps:**

1. **Package installation** — `community.general.apk` installs all baseline packages with `update_cache: true` to ensure the package index is fresh.
2. **Sudoers hardening** — `lineinfile` ensures the `#includedir` directive exists in `/etc/sudoers`, then `copy` writes the wheel sudoers drop-in. Both tasks use `visudo -cf` validation to prevent syntax errors.
3. **Service enablement** — A loop over `sshd`, `acpid`, and `syslog` ensures each service is both `enabled: true` (starts on boot) and `state: started` (running now).

### Service Bringup

Per the homelab's Service Bringup SOP, the `appliance` node is a valid target for new services. When deploying a new service here, follow the standard procedure: select the node, prepare a directory under `/opt/<service>`, and deploy. Note that on this node, service units will use **OpenRC init scripts** (placed in `/etc/init.d/` and managed via `rc-update add <service> default`) rather than `systemd` unit files. This is a critical difference from other cluster nodes where `systemd` unit files are deployed to `/etc/systemd/system/`.

### Port & Network Considerations

No services are currently registered in the node's profile with specific ports. When adding `dnsmasq` or `iptables`-based services, ensure the following default ports are accounted for:

| Service | Default Port | Protocol |
|---|---|---|
| `dnsmasq` (DNS) | 53 | UDP/TCP |
| `dnsmasq` (DHCP) | 67 | UDP |
| `sshd` | 22 | TCP |

Verify port availability before binding new services, per the SOP pre-flight checklist.

### Drift Monitoring

The node's status in the profile shows `drift: none`, meaning the detected state matches the defined state. The `detected` roles array confirms `diskless-alpine-node` is active. Any future changes to the node's configuration should be made through the Ansible playbook to maintain this clean state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep states, and hardware events like button presses. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelabs. |
| **Drift** | In this homelab's context, the difference between the *defined* (intended) configuration and the *detected* (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive that allows a user to run sudo commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other distributions. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, step-by-step instructions to carry out routine operations consistently. |
| **SSH** | Secure Shell — a cryptographic protocol for securely accessing remote machines over a network. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as which other users. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:49 PM EST.*
