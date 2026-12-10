# Multi-Site Enterprise Infrastructure

> A virtualized enterprise network with a **high-availability OPNsense firewall cluster (CARP / pfsync)**, a **WAF-protected web server (ModSecurity + OWASP CRS)**, **SIEM monitoring (Wazuh)**, **configuration management (Ansible)**, **host hardening (UFW, Fail2ban, Lynis)**, and a **site-to-site IPsec VPN** to a branch office. Every control is validated with a real attack or a real failure, not just a configuration screenshot: the WAF is tested with `sqlmap`, SSH is brute-forced with Hydra and the detection is traced end-to-end through Wazuh, the firewall cluster is failed over live, and the VPN tunnel is confirmed carrying real encrypted traffic in Wireshark.

![Architecture](00-architecture.png.png)

![Status](https://img.shields.io/badge/status-lab%20project-blue)
![Firewall](https://img.shields.io/badge/firewall-OPNsense-orange)
![WAF](https://img.shields.io/badge/WAF-ModSecurity%20%2B%20OWASP%20CRS-red)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-005571)
![Automation](https://img.shields.io/badge/automation-Ansible-black)
![VPN](https://img.shields.io/badge/VPN-IPsec-success)

---

## Table of Contents

1. [Project goals](#1-project-goals)
2. [Architecture](#2-architecture)
3. [Technology stack](#3-technology-stack)
4. [Implementation](#4-implementation)
   - [4.1 High availability: OPNsense CARP / pfsync](#41-high-availability-opnsense-cluster-carp--pfsync)
   - [4.2 Automation: Ansible](#42-automation-ansible)
   - [4.3 Web security: Docker + Nginx + ModSecurity WAF](#43-web-security-docker--nginx--modsecurity-waf)
   - [4.4 Monitoring: Wazuh SIEM](#44-monitoring-wazuh-siem)
   - [4.5 Multi-site: IPsec VPN](#45-multi-site-ipsec-vpn)
   - [4.6 Host hardening: UFW, Fail2ban, Lynis](#46-host-hardening-ufw-fail2ban-lynis)
5. [Security testing (Red Team)](#5-security-testing-red-team)
   - [5.1 SQL injection against the WAF](#51-sql-injection-against-the-waf)
   - [5.2 SSH brute-force, traced end to end](#52-ssh-brute-force-traced-end-to-end)
6. [Test results](#6-test-results)
7. [Known limitations](#7-known-limitations)
8. [Problems & lessons learned](#8-problems--lessons-learned)
9. [Possible improvements](#9-possible-improvements)
10. [Repository structure](#10-repository-structure)
11. [Legal disclaimer](#11-legal-disclaimer)
12. [Author](#12-author)

---

## 1. Project goals

This is the third project of my networking and security portfolio, built on the segmentation work from [Project 1](#) and the validation methodology from [Project 2](#). The goal was to design something closer to a real production environment, and then **prove** every claim with evidence rather than just configuration:

- **Eliminate the single point of failure** at the network edge with a firewall cluster, and actually fail it over.
- **Segment** users and servers into separate networks.
- **Protect a web service** with a Web Application Firewall, and actually attack it.
- **Detect and centralize security events** with a SIEM, and actually trigger an alert end to end.
- **Automate** server configuration with Ansible instead of manual work.
- **Connect a second site** securely over the Internet with IPsec, and actually confirm the tunnel carries traffic.
- **Harden** the exposed server and confirm the hardening score, not just that the tools are installed.

## 2. Architecture

| Network | Subnet | Purpose |
|---|---|---|
| LAN – Users | `192.168.10.0/24` | Client / attacker workstation (Kali) |
| LAN – Servers / DMZ | `192.168.20.0/24` | Web server and SIEM |
| Branch Office / Agency | `192.168.30.0/24` | Remote site reached over IPsec |
| WAN link (IPsec endpoints) | `198.51.100.1` ↔ `198.51.100.2` | Site-to-site tunnel between the two firewalls |

| Host | IP address | Role |
|---|---|---|
| OPNsense **Master** | `192.168.10.1` | Active firewall |
| OPNsense **Backup** | `192.168.10.2` | Standby firewall |
| CARP **VIP** | `192.168.10.254` | Virtual gateway shared by the cluster |
| Kali Linux | `192.168.10.200` | Red-team machine (Wireshark, sqlmap, Hydra) |
| Ubuntu Server | `192.168.20.10` | Docker host, Ansible control node, Wazuh agent |
| Wazuh SIEM | `192.168.20.150` | Log collection and alerting |
| Branch Office network | `192.168.30.0/24` | Reached through the IPsec tunnel |

**Traffic flow:** Kali → OPNsense (CARP VIP) → Ubuntu Server → Nginx WAF (HTTPS 443) → backend Nginx. The Ubuntu Server's logs are forwarded to Wazuh for monitoring. A second, independent tunnel connects the OPNsense master directly to the branch office over `198.51.100.1 ↔ 198.51.100.2`.

## 3. Technology stack

| Area | Technology |
|---|---|
| Virtualization | VirtualBox |
| Firewall / routing / VPN | OPNsense (CARP, pfsync, IPsec) |
| Servers | Ubuntu Server |
| Containers | Docker Engine |
| Web server / reverse proxy | Nginx |
| WAF | ModSecurity v3 + OWASP Core Rule Set (CRS) |
| SIEM | Wazuh (manager, dashboard, agent) |
| Automation / version control | Ansible, Git |
| Offensive tools | Kali Linux, sqlmap, Hydra, Wireshark |
| Hardening | UFW, Fail2ban, Lynis, OpenSSH source-rate penalties |

## 4. Implementation

### 4.1 High availability: OPNsense cluster (CARP / pfsync)

Two OPNsense firewalls share a **virtual IP (`192.168.10.254`)** using **CARP**. Clients use the VIP as their gateway, so if the master fails, the backup takes over the address automatically. **pfsync** synchronizes the firewall state table so existing connections survive a failover.

| Master | Backup |
|---|---|
| ![CARP master](01-carp-master.png.png) | ![CARP backup](01-carp-backup.png.png) |

**Live failover test:** a continuous ping to the VIP (`192.168.10.254`) kept running with **zero timeouts** while the master was taken down and the backup promoted itself to MASTER — direct proof the cluster, not just its configuration page, actually works.

![CARP failover — continuous ping](12-carp-failover-ping.png.png)
![CARP failover — Backup becomes MASTER](13-carp-failover-master.png.png)

### 4.2 Automation: Ansible

The Ubuntu Server acts as the Ansible control node. An inventory file lists the managed hosts and a playbook installs Nginx on `client1` (updates the apt cache, then installs the package). Running the playbook is **idempotent**: running it again changes nothing if the desired state is already reached.

```bash
ansible-playbook -i inventory.ini install-nginx.yaml
