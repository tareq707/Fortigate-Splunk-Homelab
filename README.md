# Fortigate-Splunk-Homelab

A simple homelab built in VMware Workstation Pro using FortiGate 7.6, Splunk, Ubuntu, and Kali Linux. It splits a network into WAN, LAN, and DMZ zones, sends firewall logs to Splunk, and tests how basic scans and failed logins show up.

## Folder Structure

```text
Fortigate-Splunk-Homelab/
├── README.md
├── configs/
│   ├── fortigate.conf
│   └── splunk_queries.spl
└── images/
    ├── 01_firewall_policies.png
    ├── 02_dos_policy.png
    ├── 03_packet_sniffer.png
    ├── 04_kali_nmap.png
    ├── 05_splunk_dashboard.png
    └── 06_splunk_alerts.png
```

## Tools Used

* VMware Workstation Pro
* FortiGate VM (FortiOS 7.6.9)
* Splunk Enterprise (with the Fortinet Add On)
* Ubuntu Server 26.04 (Splunk server and Nginx web server)
* Kali Linux

## Diagrams

Network layout:

```mermaid
flowchart LR
    Kali["Kali Linux (192.168.127.129)"] -->|"WAN / port1"| FGT["FortiGate (192.168.127.128)"]
    FGT -->|"DMZ / port3 (port 80)"| DMZ["Nginx Web Server (10.10.20.10)"]
    FGT -->|"LAN / port2 (UDP 1514)"| Splunk["Splunk Server (10.10.10.10)"]
    Admin["Admin PC (10.10.10.1)"] -->|"LAN / port2"| FGT
```

Log flow:

```mermaid
flowchart LR
    A["Kali / DMZ Traffic"] --> B["FortiGate"]
    B -->|"Syslog UDP 1514"| C["Splunk"]
    C --> D["Dashboard & Alerts"]
```

## Quick Overview

* **Networks:** `port1` is WAN on VMware NAT (`192.168.127.0/24`), `port2` is LAN on Host Only (`10.10.10.0/24`, gateway `10.10.10.254`), and `port3` is a separate DMZ segment (`10.10.20.0/24`, gateway `10.10.20.254`).
* **Firewall Rules:** The free FortiGate trial allows 3 policies: one for LAN to WAN (with NAT), one for LAN to DMZ (SSH, HTTP, and PING), and one for WAN to DMZ using a Virtual IP to forward port 80 to the Nginx server. Everything else hits Implicit Deny and gets logged.
* **Basic Hardening:** Admin logins are restricted to `10.10.10.0/24` with Trusted Hosts, admin access is turned off on WAN and DMZ, and a DoS policy on `port1` blocks port scans and SYN floods.
* **Splunk Logging:** FortiGate sends syslog to `10.10.10.10` on UDP port 1514 into a `fortigate` index using `fgt_log` so the Fortinet Add On parses the fields.

## Config Files

* [fortigate.conf](configs/fortigate.conf): sanitized FortiGate config (passwords and serial number removed)
* [splunk_queries.spl](configs/splunk_queries.spl): SPL queries used for the dashboard and alert

## Testing & Screenshots

**1. Firewall and DoS policies**

Verified that only the 3 rules above are allowed, Implicit Deny logs blocked traffic, and the DoS policy blocks `tcp_port_scan` and `tcp_syn_flood`.

![Firewall Policies](images/01_firewall_policies.png)
![DoS Policy](images/02_dos_policy.png)

**2. Port scan and packet capture**

From Kali, `curl http://192.168.127.128` confirmed the DMZ page loads through the Virtual IP, followed by an Nmap SYN scan across ports 1 to 500. Only port 80 came back open. A packet capture on `port1` in the FortiGate CLI confirmed the TCP handshake.

![Kali Nmap Scan](images/04_kali_nmap.png)
![Packet Sniffer](images/03_packet_sniffer.png)

**3. DMZ isolation and failed admin logins**

Connection attempts from the DMZ server (`10.10.20.10`) to Splunk (`10.10.10.10`) on ports 22, 80, 443, and 8000 were dropped by Implicit Deny. Repeated wrong password attempts on the FortiGate login page triggered a scheduled Splunk alert set to fire after 3 failed logins.

![Splunk Dashboard](images/05_splunk_dashboard.png)
![Splunk Alerts](images/06_splunk_alerts.png)
