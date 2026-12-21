# IoT Wi-Fi clients got no address: missing VLAN tag on the SSID

**When:** August 2026
**Area:** wireless, VLANs, Cisco Meraki

## Goal

Put IoT devices on their own Wi-Fi network (SSID) and their own VLAN, isolated from the rest of the lab, and use the access point's built-in IoT radio to stream Bluetooth (BLE) and Wi-Fi client telemetry to the lab's MQTT broker.

## Symptom

Devices joined the new IoT SSID but did not get a working address on the IoT VLAN, so they could not reach the broker.

## How I found it

1. **SSID settings (Meraki MR access point):** client traffic was bridged, but the SSID had **no VLAN tag** set, so IoT clients landed on the access point's default network instead of the IoT VLAN.
2. **Switch path:** the ports between the access point and the security appliance were trunks, but the IoT VLAN was not in their allowed VLAN list.

## Fix

- Set the SSID to tag client traffic with the IoT VLAN ID.
- Added the IoT VLAN to the allowed list on the trunks from the access point to the MX.
- Verified end to end: clients received addresses from the IoT VLAN, and telemetry from the access point's IoT radio arrived at the MQTT broker.

## What I took from it

- A wireless network maps to a VLAN in two places: the SSID's tag **and** every trunk on the path. Missing either one strands the clients.
- Verify from the client side (address, gateway) and from the data side (messages arriving at the broker), not only in the dashboard.
