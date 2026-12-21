# A lab VM lost its gateway: switch port drifted from trunk to access

**When:** September 2026
**Area:** switching, VLANs, Proxmox

## Symptom

A virtual machine on one of the Proxmox hosts could no longer reach its default gateway. Other devices on the same VLAN were fine, and the VM's own network settings had not changed.

## How I narrowed it down

1. **Inside the VM:** the IP address, mask and gateway were correct, so the problem was outside the VM.
2. **On the Proxmox host:** the VM's virtual NIC was still tagged with the right VLAN, and the bridge was up.
3. **On the switch (Meraki dashboard):** the port facing the Proxmox host was set to **access** mode on a single VLAN, not **trunk**.

## Why that breaks things

A Proxmox host carries several VLANs over one physical link, so the switch port must be a **trunk** that accepts tagged frames for each VLAN.

- On an **access** port the switch expects untagged traffic for one VLAN only.
- Tagged frames from the VM's VLAN were dropped, so the VM could not reach its gateway.
- VMs on the access port's own VLAN kept working, which made it look like a problem with one VM.

## Fix

- Set the port back to **trunk**, with the native VLAN and the allowed VLAN list matching the host's bridge.
- Confirmed the VM could reach its gateway again, then checked the other VLANs on the same host.

## What I took from it

- When one VM fails and its neighbours don't, compare VLAN tagging end to end: VM NIC, host bridge, switch port.
- I now check the uplink port configuration first whenever a host-level network problem appears after changes on the switch.
