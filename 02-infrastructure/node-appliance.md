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

| Function | Packages |
|---|---|
| Networking & security | `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl` |
| Shell & tooling | `bash`, `curl`, `git`, `sudo` |
| Python runtime | `python3`, `py3-pip`, `py3-virtualenv` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and deploys a drop-in file at `/etc/sudoers.d/wheel` granting full NOPASSWD sudo to both `maynard` and the `wheel` group. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

No additional services (such as `dnsmasq` or `iptables`) are currently enabled in the playbook. They are installed but not configured to run automatically. Bringing them online would require adding OpenRC service entries and corresponding configuration files.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—every task uses state-checking modules (`apk` with `state: present`, `lineinfile`, `copy` with validation) so repeated runs produce no drift.

### Service Bringup Procedure

Per the homelab Service Bringup SOP, deploying a new service on `appliance` follows these steps:

1. **Select node** — `appliance` is listed as a valid target in the inventory.
2. **Prepare directory** — Create the service directory (e.g., `/opt/<service>`).
3. **Deploy service files** — Place configuration and binaries.
4. **Enable via OpenRC** — Use `rc-update add <service> default` and `rc-service <service> start`, or extend the Ansible playbook with additional `ansible.builtin.service` entries.

> **Note:** Unlike systemd-based nodes, there is no `.service` unit file or `systemctl` command. OpenRC uses `/etc/init.d/` scripts and `rc-service` for management.

### Port Considerations

No ports are currently registered in the node's profile. When `dnsmasq` is activated, it will bind to **port 53** (DNS) and optionally **port 67/68** (DHCP). Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Drift Monitoring

The node's status is tracked in `profile_infra.yaml` under the `appliance` key. Both `defined` and `detected` states are `active` with `drift: none`, confirming the node matches its intended configuration. The `loaded_models` list is empty, as expected for a non-inference node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power events (sleep, shutdown buttons, thermal alerts). `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `BusyBox`. It's popular in containers and minimal deployments due to its small size and reduced attack surface. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage servers over SSH. It's agentless—no software needs to be installed on the target node beyond SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `homelab.local`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **drift** | The difference between a node's *defined* (intended) configuration and its *detected* (actual) state. Zero drift means the node matches its declared profile. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. It manages services via `/etc/init.d/` scripts, unlike `systemd` which uses unit files. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The homelab has a Service Bringup SOP for consistently deploying new services. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a *future* role as a `seaweedfs-volume` node for cluster storage. |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. Drop-in files in `/etc/sudoers.d/` extend it modularly. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:45 PM EST.*
