# Home SOC Lab

A segmented home network monitored by a **Wazuh SIEM**, plus an isolated attack lab for building and testing detections mapped to **MITRE ATT&CK**.

> **Status:** design stage. Build notes, rules and results are added phase by phase.

## What this project demonstrates

- Network segmentation with VLANs and firewall rules between them
- Centralised log collection: firewall logs over syslog and endpoint agents
- Writing custom detection rules, triggering them with simulated attacks, and investigating the alerts
- Mapping detections to MITRE ATT&CK techniques
- Isolating risky devices (IoT, lab VMs) from trusted ones

## Architecture (planned)

```
Internet
   |
ISP router ---- family network (unchanged)
   |
Firewall (VLANs, rules, WireGuard, logs to Wazuh)
   |
Managed switches / VLAN-capable Wi-Fi
   |-- Trusted VLAN:  desktop, Rock 5B+ (Wazuh server)
   |-- IoT VLAN:      smart devices, internet only
   |-- Lab VLAN:      mini PC (Proxmox) with Windows + Sysmon and Ubuntu
   '-- Camera VLAN:   cameras, isolated (later phase)
```

| Component | Role |
| --- | --- |
| Radxa Rock 5B+ (16 GB, ARM64) | Wazuh manager, indexer and dashboard in Docker |
| Mini PC (8 GB) running Proxmox | Lab targets: Windows evaluation VM with Sysmon, Ubuntu server |
| Desktop | Kali VM used to attack the lab |
| Firewall | Segmentation, logging, WireGuard |

## Phases

- [ ] **Phase 1:** firewall, trusted and IoT VLANs
- [ ] **Phase 2:** Wazuh on the Rock, firewall logs via syslog, agents on endpoints
- [ ] **Phase 3:** lab VMs, first custom detection (Event ID 4720, new user account created) and ATT&CK mapping
- [ ] **Phase 4:** camera VLAN, WireGuard

## Detections

| Detection | Data source | ATT&CK | Status |
| --- | --- | --- | --- |
| New local user account created (4720) | Windows Security log | T1136.001 | Planned |
| Repeated failed logons (4625) | Windows Security log | T1110 | Planned |
| Port scan against lab VLAN | Firewall logs | T1046 | Planned |

## Repository layout

```
docs/          build guides and design decisions for each phase
detections/    custom Wazuh rules and decoders
configs/       sanitised configuration snippets
screenshots/   alerts, dashboards and evidence
```

## Safety

The lab VLAN is isolated from the rest of the network. Published configs and screenshots are sanitised: no public IPs, keys or credentials.
