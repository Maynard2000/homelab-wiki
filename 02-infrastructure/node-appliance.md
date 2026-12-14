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
| System / Disk | `dosfstools`, `e2fsprogs`, `acpid` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### Privilege & Sudo Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file to `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive so that drop-in files are honored. Both operations are validated with `visudo -cf` to prevent syntax errors from locking out access.

### OpenRC Services

Because the node uses OpenRC rather than `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services at boot:

- **`sshd`** — remote SSH access for management
- **`acpid`** — ACPI event daemon for power-button and lid events
- **`syslog`** — system logging (Alpine's default syslog implementation)

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—re-running it will converge the node to the declared state without duplicating packages or sudoers entries.

### Service Bringup Procedure

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, port availability).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service artifacts** and configure the init system.

Because `appliance` runs OpenRC, any new service must provide an OpenRC init script (placed in `/etc/init.d/`) rather than a `systemd` unit file. This is a critical distinction—playbooks that deploy `systemd` units (such as `deploy_mapper.yml`) will not work on this node without adaptation.

### Port & Network Considerations

No services are currently registered with defined ports in the node profile. When deploying `dnsmasq` or `iptables` rules, ensure the following default ports are accounted for:

| Service | Port | Protocol |
|---|---|---|
| `dnsmasq` (DNS) | 53 | UDP/TCP |
| `dnsmasq` (DHCP) | 67 | UDP |
| `sshd` | 22 | TCP |

### Drift Monitoring

The node's status is tracked in `profile_infra.yaml` with three-state semantics: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Currently, all three states report `active` with zero drift, meaning the node is running exactly as declared.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events like power-button presses. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `BusyBox`. Known for its small footprint, making it ideal for containers and minimal appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. It is agentless—no software needs to be installed on the target node beyond SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. It is commonly used in small networks and homelabs as a drop-in replacement for heavier solutions like BIND or ISC DHCP. |
| **Drift** | In the homelab's state model, drift is the difference between what the operator has declared (`defined`) and what the machine is actually running (`detected`). Zero drift means perfect alignment. |
| **Iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules (netfilter). Used here for firewall and NAT management. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other Gentoo-derived distributions. It manages system services and runlevels, serving the same role as `systemd` on other distros but with a different syntax and tooling. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run commands as root or other users. Drop-in files in `/etc/sudoers.d/` allow modular, manageable rules. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of objects (files, images, blobs). The `appliance` node has a planned future role as a `seaweedfs-volume` server for cluster storage. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., DNS, DHCP). Used throughout this wiki for brevity. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:10 PM EST.*
