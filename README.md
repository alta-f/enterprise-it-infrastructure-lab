
# Enterprise IT Infrastructure & Active Directory Lab

![VMware](https://img.shields.io/badge/VMware-Workstation-607078?style=for-the-badge&logo=vmware)
![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?style=for-the-badge&logo=ubuntu)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![Networking](https://img.shields.io/badge/Networking-TCP%2FIP-green?style=for-the-badge)
![SSH](https://img.shields.io/badge/Remote_Access-SSH-black?style=for-the-badge)

## Project Overview

A hands-on IT infrastructure and desktop support home lab designed to demonstrate practical skills in Windows and Linux administration, virtualization, network diagnostics, user account management, system monitoring and remote server access.

The project also includes an Active Directory reference environment illustrating enterprise identity management, DNS and domain authentication.

## Project Objectives

- Deploy virtual machines using VMware Workstation.
- Perform Windows and Linux system administration.
- Monitor system resources and service availability.
- Perform network diagnostics and connectivity troubleshooting.
- Access Linux servers remotely using PuTTY and PowerShell.
- Manage Windows local user accounts.
- Understand enterprise Active Directory infrastructure.

## Lab Architecture

```mermaid
flowchart TD
    A[Windows 11 Host] --> B[VMware Workstation]
    B --> C[Ubuntu Server 24.04 LTS]
    B --> D[Windows 10 Pro]
    A -->|SSH - PuTTY and PowerShell| C
    C --> E[Linux Administration]
    C --> F[Resource Monitoring]
    D --> G[Desktop Support]
    D --> H[Local User Management]
    D --> I[Network Diagnostics]

    subgraph Reference Environment
        J[Windows Server - DC01]
        J --> K[Active Directory]
        J --> L[DNS Server]
        J --> M[Windows 11 Domain Client]
        K --> N[Users, Groups and OUs]
    end
```

## Technologies and Tools

| Category | Technologies |
|---|---|
| Virtualization | VMware Workstation |
| Operating Systems | Windows 10, Windows 11, Ubuntu Server |
| System Administration | PowerShell, Bash, CMD |
| Remote Access | SSH, PuTTY |
| Networking | TCP/IP, DNS, DHCP, NAT |
| Windows Utilities | Device Manager, Windows Services, System Information |
| Monitoring | Linux CLI, systemctl, uptime, free, df |
| AD Reference Environment | Windows Server, AD DS, DNS, ADUC |

---

## 01. Linux Server Administration

### Virtual Machine Configuration

Ubuntu Server deployed in VMware Workstation with virtual CPU, memory, storage and NAT networking.

![Ubuntu VM](01-Ubuntu-Server/01-vm-configuration.png)

### Remote Server Access Using PuTTY

Established an SSH session from the Windows host to Ubuntu Server.

![PuTTY SSH](01-Ubuntu-Server/02-putty-ssh-login.png)

### System Resource Monitoring

Inspected operating system information, memory utilization, disk usage, system uptime and storage partitions.

![Resource Monitoring](01-Ubuntu-Server/03-system-resource-monitoring.png)

### Network Configuration and SSH Service

Examined IP addressing, network interfaces, routing information and SSH service availability.

![Network Configuration](01-Ubuntu-Server/04-network-and-ssh-service.png)

### Remote Access Using PowerShell

Accessed Ubuntu Server through SSH using the Windows terminal and verified the active user, hostname and uptime.

![PowerShell SSH](01-Ubuntu-Server/05-powershell-ssh-session.png)

### Linux Commands Used

| Command | Purpose |
|---|---|
| `hostnamectl` | System and hostname information |
| `ip a` | Network interface information |
| `ip route` | Routing table inspection |
| `free -h` | Memory utilization |
| `df -h` | Disk space utilization |
| `lsblk` | Storage and partition information |
| `uptime` | Server uptime and system load |
| `systemctl status ssh` | SSH service monitoring |
| `whoami` | Current user verification |

---

## 02. Windows Desktop Support

### Windows Virtual Machine Configuration

Windows 10 Pro environment deployed using VMware Workstation for desktop administration and troubleshooting.

![Windows VM](02-Windows-Desktop-Support/01-vm-configuration.png)

### Network Diagnostics

Performed connectivity testing using Windows Command Prompt.

The initial ping returned a destination-host-unreachable message, identifying a connectivity issue for further troubleshooting.

![Network Diagnostics](02-Windows-Desktop-Support/02-network-diagnostics-failed-ping.png)

### Hardware and Driver Inspection

Used Device Manager to inspect hardware components, display adapters, network adapters and device drivers.

![Device Manager](02-Windows-Desktop-Support/03-device-manager.png)

### User Account Management

Created a local HelpDeskUser account using Windows PowerShell.

![User Management](02-Windows-Desktop-Support/04-local-user-creation.png)

### Windows Services Administration

Inspected Windows services, service status and startup configurations using the Services management console.

![Windows Services](02-Windows-Desktop-Support/05-windows-services.png)

### System Information and Diagnostics

Collected operating system, processor, memory, virtualization and installed update information using PowerShell.

![System Information](02-Windows-Desktop-Support/06-system-information.png)

### Windows Tools and Commands

| Tool or Command | Purpose |
|---|---|
| `hostname` | Computer identification |
| `ping` | Connectivity diagnostics |
| `ipconfig /all` | IP configuration inspection |
| `nslookup` | DNS diagnostics |
| `systeminfo` | System information |
| `New-LocalUser` | Local account creation |
| `Get-LocalUser` | Local account inspection |
| `devmgmt.msc` | Device Manager |
| `services.msc` | Windows Services |

---

## 03. Active Directory Reference Environment

> This section documents a reference lab supplied by a friend for learning enterprise Active Directory administration. It is separate from my independently implemented Windows and Linux lab.

### Domain Controller and AD DS

Reference Windows Server environment with Active Directory Domain Services and DNS roles.

![Domain Controller](03-Active-Directory-Reference/01-domain-controller-installed.png)

### Organizational Unit Structure

Enterprise directory structure containing organizational units for users, computers and security groups.

![Organizational Units](03-Active-Directory-Reference/02-ou-structure.png)

### Domain User Management

Example domain user accounts organized within the corporate directory.

![Domain Users](03-Active-Directory-Reference/03-domain-users.png)

### Security Group Management

Example IT-Support security group for centralized access management.

![Security Groups](03-Active-Directory-Reference/04-security-group.png)

### DNS Server Configuration

Forward lookup zone and DNS records supporting the corporate domain environment.

![DNS Configuration](03-Active-Directory-Reference/05-dns-zone.png)

### Windows Domain Joining

Windows 11 client connected to the `corp.local` domain.

![Domain Joining](03-Active-Directory-Reference/06-client-domain-joined.png)

### Domain Authentication

Domain user authentication and logon server verification using Windows Command Prompt.

![Domain Authentication](03-Active-Directory-Reference/07-domain-authentication.png)

---

## Skills Demonstrated

- Windows desktop administration
- Linux server administration
- VMware virtualization
- System resource monitoring
- Network connectivity diagnostics
- Windows local user management
- Remote server administration
- Hardware and driver inspection
- Windows and Linux service monitoring
- PowerShell and Linux command-line utilities
- Technical documentation

### Additional Active Directory Learning

- Active Directory Domain Services
- Organizational Units
- Domain users and security groups
- DNS administration
- Domain joining and authentication

## Project Structure

```text
enterprise-it-infrastructure-lab/
|
|-- 01-Ubuntu-Server/
|   |-- VM Configuration
|   |-- SSH Remote Access
|   |-- Resource Monitoring
|   |-- Network Configuration
|   |-- PowerShell SSH
|
|-- 02-Windows-Desktop-Support/
|   |-- VM Configuration
|   |-- Network Diagnostics
|   |-- Device Manager
|   |-- Local User Management
|   |-- Windows Services
|   |-- System Information
|
|-- 03-Active-Directory-Reference/
|   |-- Domain Controller
|   |-- Organizational Units
|   |-- Domain Users
|   |-- Security Groups
|   |-- DNS Configuration
|   |-- Domain Joining
|   |-- Domain Authentication
|
|-- README.md
```

## Project Status

- [x] Ubuntu Server deployment
- [x] Windows desktop deployment
- [x] SSH remote access
- [x] System resource monitoring
- [x] Network diagnostic testing
- [x] Local user account creation
- [x] Windows service inspection
- [x] Active Directory reference documentation
- [x] Independent Active Directory implementation
- [x] Domain password reset and account unlock testing
- [x] Group Policy configuration

## Future Enhancements

- Active Directory domain controller implementation
- Group Policy administration
- DHCP server configuration
- Remote Desktop Protocol (RDP)
- IT help desk ticket management
- Automated infrastructure monitoring

## Conclusion

This project demonstrates practical exposure to IT infrastructure operations, desktop support, system administration, networking and remote troubleshooting in a virtualized environment.


