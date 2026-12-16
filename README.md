# Technical Infrastructure Lab

**Jorge Iván Escalante Chaves** · Network monitoring & infrastructure engineer · Costa Rica (remote / hybrid)

I design, build and run a two-site enterprise-style lab: Cisco Meraki networking, Proxmox virtualization, an
internal PKI, monitoring with PRTG and Splunk, IoT sensors, and serverless data pipelines on Google Cloud. It is
where I practise, outside my day job in PRTG technical support at Paessler, what I'm moving towards next:
**CDN and web delivery, network and monitoring engineering, and data/observability roles**.

![Status](https://img.shields.io/badge/lab-live%20since%202026-2ea44f)
![Sites](https://img.shields.io/badge/sites-2-blue)
![Cloud](https://img.shields.io/badge/Google%20Cloud-serverless-4285F4)
![Networking](https://img.shields.io/badge/Cisco-Meraki-00BCEB)
![Monitoring](https://img.shields.io/badge/monitoring-PRTG%20%7C%20Splunk-orange)

**Start here:** [Skills evidence (CV-EVIDENCE.md)](CV-EVIDENCE.md) · [Live public demo](https://pm1630-public.web.app) ·
[LinkedIn](https://www.linkedin.com/in/jorge-ivan-escalante-chaves-ab823323a)

> All addresses, names and diagrams in this repo are examples. No real IPs, hostnames, keys or passwords are published.

## In 30 seconds

| | |
|---|---|
| **Experience** | 15+ years in technology: Cisco TAC (6 yrs), network & wireless design for AT&T enterprise accounts (6 yrs), PRTG support for enterprise customers across the Americas (since 2023). Electronic engineer. Co-founder and technology architect of One Smart, a Wi-Fi foot-traffic analytics company (2018–2022). |
| **What's live in this lab** | 2 sites on Cisco Meraki, 2 Proxmox hosts, site-to-site VPN over a CGNAT satellite link, internal certificate authority, PRTG and Splunk, MQTT IoT broker, and two data pipelines on Google Cloud running since Oct and Dec 2026. |
| **What it shows** | I can build things end to end, from the switch port and the VLAN to the cloud pipeline, the SQL and the dashboard, and I write down how I troubleshot them. |

## Infrastructure architecture

How the pieces connect. Example names; the real addressing stays private.

```mermaid
flowchart TB
    subgraph EDGE["IoT edge"]
        DOS["BLE dosimeter"]
        PI["Raspberry Pi collector"]
        MRBLE["Meraki AP BLE + Wi-Fi telemetry"]
        ARD["Arduino sensor nodes - planned"]
    end

    subgraph SITEA["Site A - main"]
        MXA["Meraki MX firewall<br/>VLANs: mgmt, internal, servers,<br/>DMZ, VPN, guest, IoT"]
        MSA["Meraki switch + APs<br/>IoT SSID to IoT VLAN"]
        subgraph PVE1["Proxmox host 1"]
            AD["AD DS + DNS"]
            MQTT["Mosquitto MQTT broker"]
            NGX["NGINX reverse proxy - DMZ"]
            WG["WireGuard VPN"]
            VW["Vaultwarden secrets"]
        end
        subgraph PVE2["Proxmox host 2"]
            PRTG["PRTG core<br/>Windows Server 2022"]
            CA["AD CS certificate authority"]
            SPL["Splunk Enterprise - Docker"]
            SYS["Central syslog - rsyslog"]
            BR["GCP bridge container"]
        end
    end

    subgraph SITEB["Site B - remote, CGNAT satellite"]
        MXB["Meraki MX + AP<br/>same VLAN plan"]
    end

    subgraph GCP["Google Cloud - serverless"]
        RUN["Cloud Run receivers"]
        PS["Pub/Sub + dead-letter"]
        CF["Cloud Functions"]
        BQ["BigQuery"]
        FS["Firestore"]
        LS["Looker Studio"]
        WEB["Firebase Hosting<br/>public demo page"]
    end

    MERAKI["Meraki cloud<br/>Scanning API"]

    DOS -->|BLE| PI
    PI -->|MQTT| MQTT
    MRBLE -->|MQTT| MQTT
    ARD -.->|Bluetooth, planned| PI
    MXA <-->|"WireGuard + Meraki AutoVPN"| MXB
    MQTT --> BR
    BR -->|"HTTPS batches, outbound only"| RUN
    MERAKI -->|HTTPS push| RUN
    RUN --> PS --> CF --> BQ
    RUN --> FS --> WEB
    BQ --> LS
    SYS -.->|planned| SPL
    PRTG -->|"ping, SNMP, NetFlow, REST"| MXA
    PRTG -->|"heartbeats + anomaly checks"| RUN
    CA -->|TLS certificates| NGX
```

## Knowledge architecture by technology

What I work with, grouped by layer. Every branch maps to something running or documented in these repos.

```mermaid
mindmap
  root((Lab skills))
    Networking
      Cisco Meraki MX MS MR
      VLAN segmentation 7 zones
      Site-to-site VPN WireGuard and AutoVPN
      CGNAT satellite link
      Wireless design and SSID to VLAN
      NetFlow and SNMP
    Systems and virtualization
      Proxmox VE VMs and LXC
      Linux Ubuntu and Debian
      Windows Server AD DS and DNS
      Docker and Compose
      Backups and host migration
    Security
      AD CS internal PKI and CRL
      TLS certificates
      Firewall policy per VLAN
      Secrets in Vaultwarden
      Hashing and data minimisation
      Red and blue team practice
    Monitoring and observability
      PRTG sensors ping SNMP REST push
      Heartbeats and no-data alarms
      Splunk Enterprise and SPL
      Central syslog
    IoT
      MQTT Mosquitto
      BLE GATT reverse engineering
      Raspberry Pi collectors
      Meraki BLE telemetry
      Arduino nodes planned
    Cloud and data
      Google Cloud serverless
      Cloud Run and Cloud Functions
      Pub/Sub event pipelines
      BigQuery SQL analytics
      Anomaly detection baseline
      Looker Studio dashboards
      Firestore and Firebase
    Automation
      Python
      Bash
      Ansible and Terraform in progress
```

## Featured projects

| Project | What it does | Tech | Status |
|---|---|---|---|
| [**One Smart Location**](https://github.com/jorescal/one-smart-location) | Wi-Fi location analytics from the Meraki Scanning API: visitors vs. passersby, dwell time, loyalty, device classification and hourly anomaly detection | Cloud Run, Pub/Sub, Cloud Functions, BigQuery SQL, Looker Studio, Python, PRTG | Live at 2 sites since Oct 2026 ([public demo](https://lookerstudio.google.com/reporting/a05d8e33-2949-4988-b0bb-5bcbbcd004bf)) |
| [**PM1630 radiation monitoring**](https://github.com/jorescal/pm1630-radiation) · [demo](https://pm1630-public.web.app) | Streams a Bluetooth dosimeter through the lab's MQTT broker to Google Cloud, with a private dashboard and a public page | BLE, Raspberry Pi, MQTT, Cloud Run, Firestore, BigQuery, Firebase | Live since Dec 2026 (proof of concept) |
| [**ONC IoT sensors**](https://github.com/jorescal/onc-iot-sensors) | The lab's sensor fleet: Pi gateways, Arduino nodes and MQTT automation design | Raspberry Pi, Arduino, Bluetooth, MQTT, PRTG | Pi + Meraki telemetry live; Arduino nodes planned |
| **Splunk** (in this lab) | Splunk Enterprise in Docker on a hardened VM; SPL practice on ~110k events | Splunk, Docker, Linux, iptables | Built; log and HEC feeds designed |
| **Portaretratos** (private repo) | Self-hosted family photo frames | FastAPI, React, PostgreSQL, NGINX, Terraform, Ansible | In development |

Full evidence per skill, with links to the code: **[CV-EVIDENCE.md](CV-EVIDENCE.md)**.

## At a glance

| Area | What runs in the lab |
|---|---|
| Virtualization | Two Proxmox VE hosts (VMs and LXC containers), nightly backups, tested backup/restore migration between hosts |
| Network | Cisco Meraki security appliances, switches and access points, managed from the Meraki cloud dashboard |
| Segmentation | The same VLAN plan at both sites: management, internal, servers, DMZ, VPN, guest, IoT |
| Site-to-site VPN | Direct WireGuard tunnel plus Meraki AutoVPN; one site sits behind CGNAT on satellite internet |
| PKI | Internal certificate authority (Windows AD CS) issuing TLS certificates, with CRL-based revocation |
| Monitoring | PRTG Network Monitor on a Windows Server 2022 VM: ping, SNMP, NetFlow, TLS-certificate, REST and push sensors for the lab and its cloud services (build in progress) |
| Logging | Central syslog server (rsyslog container) for both sites, and Splunk Enterprise in Docker |
| Secrets | Self-hosted password manager (Vaultwarden) for every lab credential |
| IoT | Dedicated IoT Wi-Fi network; Raspberry Pi collectors and Bluetooth (BLE) / Wi-Fi telemetry sent to an MQTT broker, bridged to Google Cloud |
| Security practice | Red/blue-team lab: man-in-the-middle tests, vulnerable web apps, packet capture and log analysis |

Example VLAN plan (both sites): `10 management | 20 internal | 30 servers | 40 DMZ | 50 VPN | 60 guest | 70 IoT`

## Troubleshooting write-ups

Real problems from the lab: what broke, how I found it, and the fix.

- [A lab VM lost its gateway: switch port drifted from trunk to access](writeups/01-trunk-drift.md) (Sep 2026)
- [IoT Wi-Fi clients got no address: missing VLAN tag on the SSID](writeups/02-iot-ssid-vlan-tag.md) (Aug 2026)

## In progress

**CDN & web delivery lab** (my current focus, planned): I'm studying DNS, HTTP/HTTPS, TLS, CDN architecture and
caching, and turning it into hands-on work:

- **NGINX edge cache:** `proxy_cache` on the DMZ NGINX server with an `X-Cache-Status` header, correct `Cache-Control` handling, and cache keys that work with signed URLs
- **Tiered caching:** a child cache at Site A and a parent cache at Site B over the site-to-site VPN, like a CDN's edge and parent tiers
- **Recursive DNS resolver:** Unbound in a container, with DNSSEC validation, blocklists (RPZ), only the resolver allowed to send DNS to the Internet, query logs to Splunk and PRTG DNS sensors
- **What I'll measure:** cache hit ratio, TTLs, negative caching and serve-stale behaviour

**Portaretratos** (in development, not deployed; code in a private repo): a family photo-frame system that runs
entirely on the lab, my hands-on project for Linux, Docker, NGINX, SQL, REST APIs and infrastructure as code.

```
 phones (web app) --HTTPS--> NGINX reverse proxy (DMZ) --> app VM: FastAPI + React -- PostgreSQL
                                                              |
 Raspberry Pi frames (kiosk browser) <------- sync over the lab network
```

**Next:** PRTG sensors for every lab device and service; syslog and Windows logs into Splunk; deploying
Portaretratos; infrastructure as code with Ansible and Terraform; preparing for the EC-Council Certified Ethical
Hacker (CEH) certification.

## About me

Network monitoring and infrastructure engineer with 15+ years in technology: Cisco TAC, network and wireless
design for AT&T accounts, and PRTG technical support for enterprise customers across the Americas. Electronic
engineer. Open to CDN, network, monitoring and wireless roles.

[LinkedIn](https://www.linkedin.com/in/jorge-ivan-escalante-chaves-ab823323a) · [GitHub](https://github.com/jorescal)
