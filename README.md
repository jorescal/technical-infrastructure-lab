# Technical Infrastructure Lab

A two-site network, monitoring and security lab that I design, build and run in Costa Rica as an independent project. I use it to practise enterprise network patterns outside my day job in network monitoring support (PRTG, Paessler).

> All addresses, names and diagrams in this repo are examples. No real IPs, hostnames, keys or passwords are published.

## At a glance

| Area | What runs in the lab |
|---|---|
| Virtualization | Two Proxmox VE hosts (VMs and LXC containers), nightly backups, tested backup/restore migration between hosts |
| Network | Cisco Meraki security appliances, switches and access point, managed from the Meraki cloud dashboard |
| Segmentation | The same VLAN plan at both sites: management, internal, servers, DMZ, VPN, guest, IoT |
| Site-to-site VPN | Direct WireGuard tunnel plus Meraki AutoVPN; one site sits behind CGNAT on satellite internet |
| PKI | Internal certificate authority (Windows AD CS) issuing TLS certificates, with CRL-based revocation |
| Monitoring | PRTG Network Monitor on a Windows Server 2022 VM: ping, SNMP, NetFlow, TLS-certificate, REST and push sensors for the lab and its cloud services (build in progress) |
| Logging | Central syslog server (rsyslog container) for both sites, and Splunk Enterprise in Docker |
| Secrets | Self-hosted password manager (Vaultwarden) for every lab credential |
| IoT | Dedicated IoT Wi-Fi network; Raspberry Pi collectors and Bluetooth (BLE) / Wi-Fi telemetry sent to an MQTT broker, bridged to Google Cloud |
| Security practice | Red/blue-team lab: man-in-the-middle tests, vulnerable web apps, packet capture and log analysis |

## Architecture (example addressing)

```
        Site A (main)                                Site B (remote, CGNAT / satellite)
  +---------------------------+                    +---------------------------+
  | Meraki MX  (VLANs 10-70)  |<== WireGuard ====> | Meraki MX  (same VLANs)   |
  |                           |<== Meraki AutoVPN=>|                           |
  | Proxmox host 1            |                    | Meraki MR access point    |
  |  - AD / DNS, MQTT broker  |                    |                           |
  |  - VPN, reverse proxy     |                    |                           |
  | Proxmox host 2            |                    |                           |
  |  - PRTG core (Win 2022)   |                    |                           |
  |  - CA, Splunk, syslog     |                    |                           |
  | Meraki MR access points   |                    |                           |
  |  - IoT SSID -> IoT VLAN   |                    |                           |
  +---------------------------+                    +---------------------------+

  Example VLAN plan (both sites):
  10 management | 20 internal | 30 servers | 40 DMZ | 50 VPN | 60 guest | 70 IoT
```

## Skills evidence

[**CV-EVIDENCE.md**](CV-EVIDENCE.md): what I've built for data collection, IoT, Splunk, BigQuery analytics, Google Cloud
and monitoring, with status (live, built or planned) and links to the code.

## Troubleshooting write-ups

Real problems from the lab: what broke, how I found it, and the fix.

- [A lab VM lost its gateway: switch port drifted from trunk to access](writeups/01-trunk-drift.md)
- [IoT Wi-Fi clients got no address: missing VLAN tag on the SSID](writeups/02-iot-ssid-vlan-tag.md)

## Related public repos

- [pm1630-radiation](https://github.com/jorescal/pm1630-radiation): proof of concept that streams a Bluetooth radiation dosimeter's readings through the lab's MQTT broker to Google Cloud (Cloud Run, Firestore, BigQuery), with a private dashboard and a [live public page](https://pm1630-public.web.app)
- [onc-iot-sensors](https://github.com/jorescal/onc-iot-sensors): the lab's IoT sensor fleet: Raspberry Pi gateways, Arduino sensor nodes and MQTT automation design
- [one-smart-location](https://github.com/jorescal/one-smart-location): Wi-Fi location analytics on Google Cloud from the Meraki Scanning API: presence alerts and visitor statistics, live for two sites since October 2026

## In progress: Portaretratos (self-hosted digital picture frames)

A family photo-frame system that I'm building to run entirely on the lab, with no cloud services. It is my hands-on project for Linux, Docker, NGINX, SQL, REST APIs and infrastructure as code. **Status: in development, not deployed yet.** The code stays in a private repo.

```
 phones (web app) --HTTPS--> NGINX reverse proxy (DMZ) --> app VM: FastAPI + React -- PostgreSQL
                                                              |
 Raspberry Pi frames (kiosk browser) <------- sync over the lab network
```

- **App:** family members upload photos from their phones; each Raspberry Pi frame shows a filtered slideshow and keeps working offline from its cache
- **Platform:** Proxmox VM built with Terraform, configured with Ansible, Docker Compose, PostgreSQL with nightly backups
- **Edge and security:** NGINX reverse proxy in the DMZ with TLS, invite-only accounts, firewall rules per VLAN
- **Monitoring:** PRTG HTTP sensor on the app's health endpoint

## In progress: CDN & web delivery lab

My current focus. I'm studying DNS, HTTP/HTTPS, TLS, CDN architecture and caching, and turning it into hands-on lab work. **Status: planned, not built yet.**

- **NGINX edge cache:** `proxy_cache` on the DMZ NGINX server with an `X-Cache-Status` header, correct `Cache-Control` handling, and cache keys that work with signed URLs
- **Tiered caching:** a child cache at Site A and a parent cache at Site B over the site-to-site VPN, similar to a CDN's edge and parent tiers
- **Recursive DNS resolver:** Unbound in a container, with DNSSEC validation, blocklists (RPZ), only the resolver allowed to send DNS to the Internet, query logs to Splunk and PRTG DNS sensors
- **What I'll measure:** cache hit ratio, TTLs, negative caching and serve-stale behaviour

## What I'm working on next

- Building out PRTG sensors for every lab device and service (SNMP, WMI, Proxmox API, alerting)
- Sending the central syslog and Windows logs into Splunk
- Deploying Portaretratos on the lab and documenting it here
- Infrastructure as code with Ansible and Terraform
- Preparing for the EC-Council Certified Ethical Hacker (CEH) certification

## About me

Network monitoring and infrastructure engineer with 15+ years in technology: Cisco TAC, network and wireless design for AT&T accounts, and PRTG technical support for enterprise customers across the Americas. Electronic engineer.

[LinkedIn](https://www.linkedin.com/in/jorge-ivan-escalante-chaves-ab823323a)
