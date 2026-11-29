
<div align="center">

# Enterprise IT Infrastructure & Active Directory Lab

**Virtualization | System Administration | Networking | Technical Support**

![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

</div>

---

## Project Overview

A virtualized enterprise IT infrastructure lab focused on Windows and Linux system administration, desktop support, network diagnostics, remote access, user management and infrastructure monitoring.

The lab simulates common IT support and system administration tasks, alongside an Active Directory reference environment for understanding enterprise identity management.

## Infrastructure Architecture

```mermaid
flowchart TD
    HOST["Physical Host Machine"] --> VM["VMware Workstation"]
    VM --> NAT["Virtual NAT Network"]
    NAT --> UB["Ubuntu Server 24.04 LTS"]
    NAT --> WIN["Windows 10 Pro"]

    HOST -->|SSH / PuTTY| UB
    HOST -->|PowerShell SSH| UB

    UB --> L1["Linux Administration"]
    UB --> L2["Resource Monitoring"]
    UB --> L3["Service Management"]

    WIN --> W1["Desktop Support"]
    WIN --> W2["User Management"]
    WIN --> W3["Network Diagnostics"]

    style HOST fill:#1e3a5f,color:#fff
    style VM fill:#64748b,color:#fff
    style NAT fill:#0f766e,color:#fff
    style UB fill:#e95420,color:#fff
    style WIN fill:#0078d6,color:#fff
```

## Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=windows,ubuntu,linux,bash,powershell,git,github" />

</div>

| Layer | Technologies |
|---|---|
| Virtualization | VMware Workstation |
| Operating Systems | Windows 10/11, Ubuntu Server 24.04 LTS |
| Administration | PowerShell, Bash, CMD |
| Networking | TCP/IP, NAT, DNS, DHCP concepts |
| Remote Access | SSH, PuTTY |
| Diagnostics | Device Manager, System Information |
| Monitoring | systemctl, uptime, free, df, lsblk |
| Identity Management Reference | Active Directory, AD DS, DNS |

---

## 01. Linux Server Administration

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/ubuntu/ubuntu-original.svg" width="65" />

### Implementation

- Ubuntu Server deployment using VMware.
- Virtual CPU, memory and storage configuration.
- SSH remote access using PuTTY and PowerShell.
- Network interface and routing inspection.
- CPU load, memory and storage monitoring.
- SSH service status verification.

### Remote Administration Workflow

```mermaid
sequenceDiagram
    participant A as Administrator
    participant P as PuTTY / PowerShell
    participant S as Ubuntu Server

    A->>P: Initiate SSH connection
    P->>S: Connect through TCP port 22
    S-->>P: Authentication request
    P->>S: User authentication
    S-->>A: Remote terminal access
    A->>S: Execute administration commands
    S-->>A: System information and results
```

### Linux Commands

| Command | Function |
|---|---|
| `hostnamectl` | System identification |
| `ip a` | Network interfaces |
| `ip route` | Routing table |
| `free -h` | Memory utilization |
| `df -h` | Disk utilization |
| `lsblk` | Storage devices |
| `uptime` | System uptime and load |
| `systemctl status ssh` | SSH service status |
| `whoami` | User verification |

[View Lab Documentation](./01-Ubuntu-Server/)

---

## 02. Windows Desktop Support

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/windows11/windows11-original.svg" width="65" />

### Implementation

- Windows 10 Pro virtual machine deployment.
- Local user account creation using PowerShell.
- Hardware and device driver inspection.
- Windows service management and inspection.
- Operating system and hardware diagnostics.
- Network connectivity testing.

### Troubleshooting Workflow

```mermaid
flowchart TD
    A["Identify Issue"] --> B["Collect System Information"]
    B --> C["Check Hardware and Services"]
    C --> D["Perform Network Diagnostics"]
    D --> E{"Issue Identified?"}
    E -->|Yes| F["Determine Corrective Action"]
    E -->|No| G["Further Investigation"]
    G --> B
    F --> H["Verify Resolution"]
    H --> I["Document Findings"]

    style A fill:#0078d6,color:#fff
    style E fill:#b45309,color:#fff
    style I fill:#15803d,color:#fff
```

*The workflow represents the standard troubleshooting approach. The lab connectivity test identified a destination-host-unreachable issue requiring further investigation.*

### Windows Administration Tools

| Tool | Function |
|---|---|
| PowerShell | User and system administration |
| Command Prompt | Network diagnostics |
| Device Manager | Hardware and driver inspection |
| Windows Services | Service status inspection |
| System Information | Hardware and OS diagnostics |

[View Lab Documentation](./02-Windows-Desktop-Support/)

---

## 03. Active Directory Reference Environment

### Enterprise Domain Architecture

```mermaid
flowchart TD
    DC["Windows Server - DC01"]
    DC --> AD["Active Directory Domain Services"]
    DC --> DNS["DNS Server"]
    AD --> DOMAIN["corp.local"]
    DOMAIN --> USERS["Corp-Users OU"]
    DOMAIN --> COMPUTERS["Corp-Computers OU"]
    DOMAIN --> GROUPS["Corp-Groups OU"]
    GROUPS --> IT["IT-Support Security Group"]
    DNS --> CLIENT["Windows 11 Client"]
    CLIENT -->|Domain Authentication| DC

    style DC fill:#0078d6,color:#fff
    style AD fill:#4338ca,color:#fff
    style DNS fill:#0f766e,color:#fff
    style DOMAIN fill:#64748b,color:#fff
    style CLIENT fill:#0078d6,color:#fff
```

### Reference Modules

- Active Directory Domain Services
- Domain controller configuration
- Organizational units
- Domain user management
- Security groups
- DNS forward lookup zones
- Windows domain joining
- Domain authentication

*This section contains peer-provided reference documentation for learning enterprise Active Directory administration.*

[View Active Directory Reference Documentation](./03-Active-Directory-Reference/)

---

## Infrastructure Monitoring

```mermaid
flowchart LR
    A["Infrastructure"] --> B["System Health"]
    A --> C["Network Health"]
    A --> D["Service Health"]

    B --> E["CPU Load"]
    B --> F["Memory"]
    B --> G["Storage"]

    C --> H["IP Addressing"]
    C --> I["Connectivity"]
    C --> J["Routing"]

    D --> K["SSH Service"]
    D --> L["Windows Services"]
```

## Technical Skills

| Infrastructure | System Administration | Technical Support |
|---|---|---|
| VMware Virtualization | Windows Administration | Desktop Troubleshooting |
| TCP/IP Networking | Linux Administration | Hardware Diagnostics |
| NAT Networking | User Management | Driver Inspection |
| Network Diagnostics | Service Monitoring | Remote Support |
| SSH Connectivity | Resource Monitoring | Technical Documentation |

## Repository Structure

```text
enterprise-it-infrastructure-lab/
│
├── 01-Ubuntu-Server/
├── 02-Windows-Desktop-Support/
├── 03-Active-Directory-Reference/
└── README.md
```

## Lab Documentation

| Module | Documentation |
|---|---|
| Linux Server Administration | [Explore](./01-Ubuntu-Server/) |
| Windows Desktop Support | [Explore](./02-Windows-Desktop-Support/) |
| Active Directory Reference | [Explore](./03-Active-Directory-Reference/) |

## Project Status

- [x] Virtual machine deployment
- [x] Windows desktop administration
- [x] Linux server administration
- [x] SSH remote access
- [x] Network diagnostic testing
- [x] Local user management
- [x] System resource monitoring
- [x] Service inspection
- [x] Active Directory reference documentation

## Future Enhancements

- Independent Active Directory implementation
- Group Policy management
- DHCP server deployment
- Remote Desktop Protocol
- IT help desk ticketing
- Automated infrastructure monitoring

---

<div align="center">





</div>
