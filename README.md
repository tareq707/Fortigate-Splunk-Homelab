# FortiGate and Splunk Security Homelab

This project is a virtual network security and SOC homelab built in VMware Workstation Pro. I set up a segmented three zone network protected by a FortiGate firewall, forwarded all firewall logs to a Linux Splunk Enterprise server, and ran simulated attacks from Kali Linux to test my firewall rules, detections, and alerts.

## Lab Topology and IP Plan

* **Firewall:** FortiGate VM (FortiOS 7.6.9)
* **WAN Zone (`port1`):** `192.168.127.0/24` (FortiGate WAN IP `192.168.127.128` and Kali Linux attacker `192.168.127.129`)
* **LAN Zone (`port2`):** `10.10.10.0/24` (Gateway `10.10.10.254`, Splunk server `10.10.10.10`, Admin PC `10.10.10.1`)
* **DMZ Zone (`port3`):** `10.10.20.0/24` (Gateway `10.10.20.254`, Ubuntu Nginx web server `10.10.20.10`)

## What I Configured

1. **Network Segmentation and Firewall Policies:** Built three firewall policies to allow outbound LAN internet access with NAT, allow admin access from LAN into the DMZ, and publish the DMZ web server on TCP port 80 using a FortiGate Virtual IP (Destination NAT). All unauthorized traffic, including any connection from the DMZ back into the internal LAN, is blocked and logged by the Implicit Deny rule.
2. **Firewall Hardening and DoS Protection:** Restricted firewall admin logins to the `10.10.10.0/24` LAN subnet using Trusted Hosts, disabled management access on WAN and DMZ ports, and configured an L4 DoS policy on `port1` to block and log TCP port scans and SYN floods.
3. **Centralized Logging in Splunk:** Configured FortiGate to forward real time syslog over UDP port 1514 into a dedicated `fortigate` index on an Ubuntu 26.04 LTS server running Splunk Enterprise 10.6 under a dedicated `splunk` Linux user, parsed with the Fortinet Add On for Splunk.

### Firewall Policies

![FortiGate Firewall Policies](screenshots/01_firewall_policies.png)

### WAN DoS Protection Policy

![FortiGate DoS Policy](screenshots/02_dos_policy.png)

## Attack Simulations and Detections

### 1. External Reconnaissance and Port Scanning
From Kali Linux (`192.168.127.129`) on the WAN network, I tested public access to the DMZ web portal through the FortiGate Virtual IP and ran an Nmap TCP SYN scan across ports 1 to 500 against `192.168.127.128`. Only port 80 was reachable while all other ports were filtered and flagged by the FortiGate DoS sensor (`tcp_port_scan` and `tcp_syn_flood`). I also verified live packet flow on `port1` using the FortiOS CLI packet sniffer.

![Kali Web Check and Nmap Scan](screenshots/04_kali_nmap_scan.png)

![FortiGate CLI Packet Capture](screenshots/03_cli_packet_sniffer.png)

### 2. Compromised DMZ Lateral Movement Test
To verify zone isolation, I simulated a compromised DMZ web server (`10.10.20.10`) attempting to probe internal LAN ports (`22`, `80`, `443`, and `8000`) on `10.10.10.10`. Every connection attempt was dropped by FortiGate (`policyid=0`) and recorded in Splunk.

### 3. Firewall Admin Brute Force Alerting
I generated repeated failed login attempts against the FortiGate admin portal and configured a scheduled High severity alert in Splunk to trigger whenever three or more failed admin logins occur.

## Splunk SOC Dashboard and Triggered Alerts

I wrote custom SPL queries to monitor external port scans and DoS blocks, blocked DMZ to LAN pivot attempts, failed admin logins, and allowed versus blocked traffic over time.

![Splunk SOC Monitoring Dashboard](screenshots/05_splunk_soc_dashboard.png)

![Splunk Triggered Alerts](screenshots/06_splunk_triggered_alert.png)

## Lessons Learned During the Build

* **Working Within Evaluation Limits:** The free FortiGate VM license caps the firewall at three interfaces and three policies. I removed unused default virtual interfaces (`fortilink` and wireless mesh) in the CLI so all three physical ports could be used cleanly.
* **Splunk CIM Field Normalization:** The Fortinet Add On normalizes FortiOS `deny` actions into `blocked` inside Splunk, so I updated my SPL queries to match both values.
* **Linux Disk and Permission Setup:** Ubuntu Server only allocated half of the virtual disk to the root LVM volume by default, which triggered Splunk's 5 GB minimum free disk check. Expanding the logical volume to 100 percent and assigning `/opt/splunk` ownership to the `splunk` service user fixed both issues.

## Project Files

* [`configs/fortigate_sanitized.conf`](configs/fortigate_sanitized.conf) contains the sanitized FortiOS 7.6.9 CLI configuration.
* [`configs/splunk_queries.spl`](configs/splunk_queries.spl) contains the SPL queries used for the SOC dashboard and scheduled alert.
