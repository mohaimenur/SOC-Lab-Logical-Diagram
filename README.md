# SOC Lab: Logical Diagram

Network design for a cloud-hosted Security Operations Center (SOC) home lab. The lab is designed to collect logs from exposed servers, detect attacks in Elastic, and track alerts as tickets.

> **Status:** Design stage. This repository contains the logical diagram for the lab; the build has not been documented here yet.

## Logical Diagram

![SOC lab logical diagram](diagrams/logical-diagram.png)

## Components

| Component | Location | Role |
|---|---|---|
| Elastic & Kibana | Vultr private network | SIEM: stores, searches and visualises logs, and raises alerts |
| Fleet Server | Vultr private network | Centrally manages the Elastic Agents |
| Windows Server (RDP enabled) | Vultr private network | Monitored endpoint and target |
| Ubuntu Server (SSH enabled) | Vultr private network | Monitored endpoint and target |
| osTicket Server | Vultr private network | Ticketing system for tracking alerts |
| SOC Analyst Laptop | External | Accesses Elastic/Kibana through the web GUI |
| Attacker Laptop (Kali Linux) | External | Simulates attacks against the lab |
| C2 Server (Mythic) | External | Command-and-control server for attack simulation |

## Network

| Setting | Value |
|---|---|
| Cloud provider | Vultr |
| Private network | `172.31.0.0/24` |
| Usable IP range | `172.31.0.1` to `172.31.0.254` |
| Subnet mask | `255.255.255.0` |

## Data Flow

1. **Log collection:** Elastic Agents on the Windows and Ubuntu servers forward logs to Elastic.
2. **Agent management:** Both agents are managed by the Fleet Server, which communicates with Elastic & Kibana.
3. **Alerting and ticketing:** Elastic and osTicket exchange alerts and tickets.
4. **Analysis:** The SOC analyst connects to Kibana over the internet through the web GUI.
5. **Attack simulation:** The Kali Linux laptop and the Mythic C2 server reach the lab over the internet.

## Security Considerations

- RDP and SSH are common brute-force targets. They are enabled here on purpose, to generate realistic attack data.
- The Windows and Ubuntu servers should hold no real data or reused credentials.
- Access to Kibana, Fleet Server and osTicket should be limited by firewall rules to trusted IP addresses.
- Attack tools are for use only against systems in this lab.

## Repository Structure

```text
.
├── README.md
└── diagrams/
    ├── logical-diagram.drawio   # Editable source
    └── logical-diagram.png      # Exported image
```

To edit the diagram, open `diagrams/logical-diagram.drawio` in [draw.io](https://app.diagrams.net).

## Credits

Lab design based on the SOC project video series by [MyDFIR](https://www.youtube.com/@MyDFIR).
