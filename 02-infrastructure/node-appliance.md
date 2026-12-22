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
| **Networking** | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| **Disk & FS tools** | `dosfstools`, `e2fsprogs` |
| **Python tooling** | `python3`, `py3-pip`, `py3-virtualenv` |
| **Utilities** | `bash`, `curl`, `git`, `openssl`, `sudo` |

### Sudo & User Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` and `%wheel` members can execute any command without a password.
- `requiretty` is disabled for `maynard`, allowing non-interactive sudo usage (e.g., from scripts or CI pipelines).

All sudoers files are validated with `visudo -cf` to prevent syntax errors that could lock out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for administration |
| `acpid` | ACPI event daemon (power button, lid events) |
| `syslog` | System logging (Alpine's built-in syslogd) |

These are the minimum services required for a manageable, observable node. No application-level services (such as `dnsmasq` or `iptables` rules) are enabled by default—they are available but require explicit configuration before activation.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent: package installation uses `state: present`, sudoers files are managed declaratively, and service states are set to `enabled` and `started`.

To deploy or re-apply configuration:

```bash
ansible-playbook -i ~/homelab-iac/inventory.json appliance.yml
```

### Service Bringup SOP

Per the homelab Service Bringup Standard Operating Procedure, `appliance` is a valid node selection when deploying new services. The standard workflow is:

1. **Select node** — confirm `appliance` has sufficient resources for the service.
2. **Prepare directory** — create `/opt/<service>` on the node.
3. **Deploy service files** — place binaries, configs, and [OpenRC](/glossary#openrc) init scripts.
4. **Enable and start** — use `rc-update add <service> default` and `rc-service <service> start`.

Note that the standard systemd unit file pattern used on other nodes (e.g., `deploy_mapper.yml` writing to `/etc/systemd/system/`) does **not** apply here. OpenRC requires init scripts in `/etc/init.d/` and `rc.conf` entries instead.

### Ports & Network

No service ports are currently registered in the node profile. When `dnsmasq` is activated, it will bind to **port 53** (DNS) and potentially **port 67/68** (DHCP). The `iptables` package provides packet filtering but does not open ports—it restricts them. Verify port availability before binding new services per the SOP pre-flight checklist.

### Drift Monitoring

The node's status is tracked in `profile_infra.yaml` with defined, detected, and future states all set to `active` and drift reported as `none`. Any manual changes outside the Ansible playbook will be flagged as drift on the next discovery cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that lets the OS manage power events like sleep, shutdown, and lid close. `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `homelab.local`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelabs where a full BIND or ISC DHCP setup would be overkill. |
| **Drift** | A state where the actual configuration of a node diverges from its declared intent in the IaC (Infrastructure as Code) repository. |
| **IaC** | Infrastructure as Code. The practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init System** | The first process started at boot that manages all other processes. Common examples include `systemd` (most Linux distros) and `OpenRC` (Alpine, Gentoo). |
| **Iptables** | A user-space program to configure the Linux kernel packet filtering ruleset. Used for firewalling, NAT, and port forwarding. |
| **Musl libc** | A lightweight, standards-compliant C standard library used by Alpine Linux as an alternative to glibc. |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo. Manages services via scripts in `/etc/init.d/` and runlevel configuration in `/etc/conf.d/`. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for performing routine operations. |
| **Sudoers

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:37 AM EST.*
