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

This is the third project of my networking and security portfolio. The goal was to design something closer to a real production environment, and then **prove** every claim with evidence rather than just configuration:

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

### 4.2 Automation: Ansible

The Ubuntu Server acts as the Ansible control node. An inventory file lists the managed hosts and a playbook installs Nginx on `client1` (updates the apt cache, then installs the package). Running the playbook is **idempotent**: running it again changes nothing if the desired state is already reached.

```bash
ansible-playbook -i inventory.ini install-nginx.yaml
```

![Ansible run](04-ansible-playbook.png.png)

*Result: `ok=3 changed=1 failed=0` – the apt cache was refreshed (changed) and the Nginx package task completed successfully.*

### 4.3 Web security: Docker + Nginx + ModSecurity WAF

Two containers run on the Ubuntu Server:

| Container | Image | Role | Exposed |
|---|---|---|---|
| `nginx-waf` | `owasp/modsecurity-crs:nginx-alpine` | Reverse proxy with ModSecurity + OWASP CRS | `443` (HTTPS → container port 8443) |
| `waf-backend` | `nginx:alpine` | Protected web application | `80` (internal only) |

Only the WAF is reachable from outside; the backend is not published to the network. Every request must pass through the WAF first.

![Docker containers](05-docker-compose.png.png)

The WAF loads the OWASP Core Rule Set v4 with these settings:

| Setting | Value |
|---|---|
| Blocking paranoia level | `1` |
| Inbound anomaly score threshold | `5` |
| Outbound anomaly score threshold | `4` |
| ModSecurity | v3 (libmodsecurity 3.0.17, nginx connector 1.0.4) |

![WAF startup](09b-waf-crs-startup.png.png)

Normal browsing works: the site is reachable from the Kali machine.

![Nginx page via Kali](06-https-nginx.png.png)

### 4.4 Monitoring: Wazuh SIEM

A Wazuh agent on the Ubuntu Server sends its logs to the Wazuh manager at `192.168.20.150`. The dashboard shows the agent as **active** and aggregates alerts by severity.

![Wazuh overview](07-wazuh-dashboard.png.png)

Beyond passive monitoring, Wazuh was tested against a **real, live SSH brute-force attack** — see [section 5.2](#52-ssh-brute-force-traced-end-to-end) for the full chain of evidence.

### 4.5 Multi-site: IPsec VPN

The OPNsense master establishes an **IPsec site-to-site tunnel** to the branch office over `198.51.100.1 ↔ 198.51.100.2`. Phase 1 and Phase 2 are both up, with Phase 2 covering `192.168.10.0/24 ↔ 192.168.30.0/24`:

![IPsec status overview](02-vpn-ipsec-status.png.png)

**The tunnel actually carries traffic.** A ping from Kali in the Users network to `192.168.30.1` in the branch office succeeds end to end:

![Ping to branch office over IPsec](02-vpn-ping-kali.png.png)

**And it's genuinely encrypted.** A Wireshark capture on the WAN link shows only **ESP** packets between the two tunnel endpoints — no plaintext, confirming the data is actually encrypted in transit rather than just "configured":

![Wireshark — IPsec ESP traffic](20-wireshark-vpn-esp.png.png)

### 4.6 Host hardening: UFW, Fail2ban, Lynis

The Ubuntu Server runs a layered defense in addition to the network-level OPNsense rules:

- **UFW** is active with a default-deny incoming policy, explicitly allowing only `22/tcp` (SSH), `80/tcp` (HTTP) and `514/udp` (syslog forwarding to Wazuh):

  ![UFW status](16-ufw.png.png)

- **Fail2ban** is active with the `sshd` jail enabled:

  ![Fail2ban status](15-fail2ban.png.png)

- **Lynis** was run for a system-hardening audit:

  ```bash
  sudo grep -i "hardening_index" /var/log/lynis-report.dat
  ```

  ![Lynis hardening index](17-lynis.png.png)

  Current score: **61/100**. This is an honest, unembellished result — see [section 7](#7-known-limitations) for what's planned to raise it.

## 5. Security testing (Red Team)

### 5.1 SQL injection against the WAF

From the Kali machine (`192.168.10.200`) I attacked the web server with **sqlmap**, an automated SQL-injection tool:

```bash
sqlmap -u "https://192.168.20.10/?id=1" --batch --random-agent
```

![sqlmap start](11a-sqlmap-waf-detected.png.png)

**Result:** sqlmap itself reported that the target is *"protected by some kind of WAF/IPS"* and concluded that the `id` parameter is not injectable. **90 requests were answered with `403 Forbidden`.**

![sqlmap blocked](11-sqlmap-waf-block.png.png)

**What the WAF logged:** the ModSecurity audit log shows *why* the requests were blocked:

| Rule ID | Rule | Severity | Score |
|---|---|---|---|
| `942100` | SQL Injection attack detected via libinjection | Critical | 5 |
| `920350` | Host header is a numeric IP address | Warning | 3 |
| `949110` | Inbound anomaly score exceeded (**total 8 ≥ threshold 5**) | – | → **403** |

![ModSecurity audit log](09-modsecurity-logs.png.png)

The CRS works with **anomaly scoring**: each matching rule adds points, and when the total reaches the threshold (5) the request is blocked. A SQL-injection payload alone (critical = 5) already reaches the threshold.

### 5.2 SSH brute-force, traced end to end

To test SSH exposure and the SIEM's detection capability together, I ran **Hydra** from Kali directly against the Ubuntu Server:

```bash
hydra -l ahmed -P pass.txt ssh://192.168.20.10
```

![Hydra attack on the server](19b-hydra-command.png.png)

**Result:** `0 valid password found` — the password list didn't match, and the attack produced three independent, mutually consistent pieces of evidence:

1. **The server's own log**, via `journalctl`, shows every failed session — and, notably, **OpenSSH's built-in `srclimit_penalise` automatically activating a 20-second penalty** against the attacking IP after repeated failures, with no extra configuration required:

   ![journalctl — sshd penalty](20-ubuntu-auth-log.png.png)

2. **Wazuh detected the attack and classified it correctly**, mapping it to **MITRE ATT&CK T1110.001 (Password Guessing)** and **T1021.004 (Remote Services: SSH)**, with the correct source IP (`192.168.10.200` = Kali) and 26 hits in the 15-minute window:

   ![Wazuh detects the brute-force](19-wazuh-hydra.png.png)

3. **Timestamps line up across all three sources** (Hydra, `journalctl`, Wazuh) to the second, confirming the detection pipeline has no meaningful lag between the attack and the alert.

This closes the loop between "a SIEM is installed" and "the SIEM correctly detects and classifies a real attack in near real time."

## 6. Test results

| # | Test | Expected | Result |
|---|---|---|---|
| 1 | CARP virtual IP on master / backup | Master = MASTER, Backup = BACKUP | ✅ Pass |
| 2 | **CARP failover under load** | VIP stays reachable through failover | ✅ Pass — continuous ping, zero timeouts |
| 3 | Ansible playbook installs Nginx on `client1` | `failed=0` | ✅ Pass |
| 4 | WAF and backend containers running | `Up`, WAF `healthy` | ✅ Pass |
| 5 | Web server reachable from Kali via WAF | Nginx welcome page | ✅ Pass |
| 6 | SQL injection with sqlmap | Blocked (403) | ✅ Pass |
| 7 | WAF logs the attack with rule IDs | Audit log entries | ✅ Pass |
| 8 | Wazuh agent connected | Agent *Active* | ✅ Pass |
| 9 | **SSH brute-force against the real server** | Detected and classified | ✅ Pass — MITRE T1110.001 / T1021.004 |
| 10 | **OpenSSH automatic rate-limiting** | Penalty activated | ✅ Pass — 20s penalty confirmed in logs |
| 11 | **IPsec tunnel to branch office** | Tunnel established + traffic flows | ✅ Pass — Phase 1/2 up, ping succeeds, ESP confirmed in Wireshark |
| 12 | **UFW / Fail2ban / Lynis on the server** | Active and configured | ✅ Pass — jail `sshd` active, hardening index 61 |

## 7. Known limitations

Being transparent about what's not yet perfect:

- **Kali's default gateway is the master's real IP (`192.168.10.1`), not the CARP VIP (`192.168.10.254`).** The failover test (#2 above) pings the VIP directly, which proves the cluster itself works, but a client configured this way would **not** automatically fail over in real use, since its traffic is hardcoded to the master's address rather than the shared virtual one. **Fix:** point Kali's (and ideally every client's) default gateway at the VIP, then repeat the failover test through that gateway.
- **Lynis hardening index is 61/100** — a reasonable baseline, not a strong score. Lynis's own report lists specific, actionable suggestions to raise it; this hasn't been done yet.
- **No confirmation that Fail2ban actually banned the attacking IP** (`fail2ban-client status sshd` would show it in the ban list) — the jail is active and OpenSSH's own penalty fired, but Fail2ban's own action wasn't separately confirmed.
- **Self-signed TLS certificate** on the WAF — fine for a lab, not production-appropriate.

## 8. Problems & lessons learned

- **Anomaly scoring** – a WAF rarely blocks on a single rule; understanding the score and threshold is essential to tune false positives.
- **A client's gateway setting matters as much as the cluster itself** – an HA firewall pair is only as good as the clients that are actually configured to use its shared address.
- **"Service is running" isn't the same as "service is working."** Every control in this project was tested with an actual action (a scan, a ping, a login attempt), not just a status page.
- **OpenSSH has useful rate-limiting built in** (`srclimit_penalise`) that activates automatically without any extra configuration.
- **Rebuilding a lab** – document configurations and take snapshots before changing network settings. A factory reset can destroy hours of work.

## 9. Possible improvements

- Point every client's default gateway at the CARP VIP and repeat the failover test through it.
- Raise the Lynis hardening index using its own suggested fixes, and re-run the audit to show the delta.
- Confirm Fail2ban's own ban list after an attack.
- Add a TLS certificate with a proper issuer chain instead of a self-signed one.
- Forward ModSecurity audit logs to Wazuh and build a custom dashboard/alert for WAF blocks.
- Store secrets in Ansible Vault.
- Add a second ISP/WAN for a fully redundant edge.

## 10. Repository structure

All screenshots are stored directly in the repository root alongside `README.md`:

```
multi-site-enterprise-infrastructure/
├── README.md
├── 00-architecture.png.png
├── 01-carp-master.png.png
├── 01-carp-backup.png.png
├── 02-vpn-ipsec-status.png.png
├── 02-vpn-ping-kali.png.png
├── 04-ansible-playbook.png.png
├── 05-docker-compose.png.png
├── 06-https-nginx.png.png
├── 07-wazuh-dashboard.png.png
├── 09-modsecurity-logs.png.png
├── 09b-waf-crs-startup.png.png
├── 11-sqlmap-waf-block.png.png
├── 11a-sqlmap-waf-detected.png.png
├── 12-carp-failover-ping.png.png
├── 15-fail2ban.png.png
├── 16-ufw.png.png
├── 17-lynis.png.png
├── 18-kali-route.png.png
├── 19-wazuh-hydra.png.png
├── 19b-hydra-command.png.png
├── 20-ubuntu-auth-log.png.png
└── 20-wireshark-vpn-esp.png.png
```

## 11. Legal disclaimer

All attacks in this project were performed **only against my own virtual lab**, which I own and control. Never run tools such as sqlmap or Hydra against systems without the explicit written permission of their owner. This repository is for educational purposes.

## 12. Author

**Ahmed Najari** – IT / network technician, Medenine (Tunisia), aiming for an apprenticeship as *Fachinformatiker für Systemintegration* in Germany.

- Fiber optic technician (splicing, OTDR and attenuation measurements)
- Preparing for CCNA
- GitHub: [github.com/Ahmednajari](https://github.com/Ahmednajari)
- LinkedIn: `<www.linkedin.com/in/ahmed-najari-472546234>`

⭐ If you find this project useful, feel free to star the repository.
