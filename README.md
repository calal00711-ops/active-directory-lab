# Active Directory Administration Lab

## Project Overview

This project documents hands-on experience deploying and administering Active Directory Domain Services (AD DS) in a VMware virtualized environment.

The lab focuses on Windows Server administration, domain configuration, user account management, network troubleshooting, and technical verification.

The project demonstrates practical skills relevant to IT Help Desk, Desktop Support, and Junior Systems Administration positions.

---

## Lab Environment

| Component | Technology |
|---|---|
| Virtualization | VMware Workstation |
| Server operating system | Windows Server 2025 |
| Client operating system | Windows 11 |
| Directory services | Active Directory Domain Services |
| Administrative tools | Server Manager, PowerShell, ADUC |
| Networking | TCP/IP, DNS, VMware NAT |
| Lab domain | corp.calvinlab.test |

All activities were performed in a controlled training environment.

---

## Project Objectives

1. Install Active Directory Domain Services.
2. Configure a Windows Server domain controller.
3. Verify domain configuration.
4. Practice Active Directory administration.
5. Create and review user accounts.
6. Examine network configuration and connectivity.
7. Troubleshoot configuration problems.
8. Document technical results.

---

## 1. Active Directory Domain Deployment

Active Directory Domain Services was installed on Windows Server.

The server was promoted to a domain controller for the lab environment.

The deployment provided a directory service for centralized user account administration.

### Evidence

![Domain Created](01-domain-created.png)

---

## 2. Active Directory Administration

Active Directory Users and Computers was used to inspect and administer the directory environment.

The management console provides access to domain objects, including users, groups, computers, and organizational units.

### Evidence

![Active Directory Console](02-active-directory-console.png)

---

## 3. Organizational Unit Administration

The lab included examining the organizational unit structure used to organize directory objects.

Organizational units provide a logical structure for managing users and computers.

### Evidence

![Employees Organizational Unit](03-employees-ou.png)

---

## 4. User Account Administration

The lab included creating and reviewing Active Directory user accounts.

Account administration activities included examining user properties and account organization.

These activities demonstrate foundational identity and access management skills.

### Evidence

![Active Directory Users](04-users-created.png)

---

## 5. Domain Controller Network Configuration

The Windows Server network configuration was examined to understand IP addressing and connectivity requirements.

Network administration activities included reviewing:

- IPv4 addressing
- Subnet configuration
- Default gateway
- DNS settings
- VMware virtual network connectivity

### Evidence

![Domain Controller IP Configuration](05-domain-controller-ip.png)

---

## 6. PowerShell Administration

PowerShell was used to inspect Windows Server configuration and verify Active Directory installation.

Example commands used during the lab:

```powershell
Get-WindowsFeature -Name AD-Domain-Services
```

Checks whether the Active Directory Domain Services role is installed.

```powershell
Get-NetIPConfiguration
```

Displays network interface configuration, including IP addresses and gateway information.

```powershell
Get-ComputerInfo | Select-Object CsName, CsDomain, CsPartOfDomain
```

Displays computer identity and domain membership information.

---

## 7. Troubleshooting Experience

### Active Directory Installation

PowerShell commands were used to install and verify the Active Directory Domain Services role.

An initial command-entry issue was corrected, and the role installation was verified.

### Network Configuration

The virtual network environment required investigation of DHCP-assigned addresses, VMware NAT configuration, and connectivity.

Troubleshooting activities included:

- Inspecting assigned IP addresses
- Reviewing gateway settings
- Examining VMware virtual network configuration
- Testing network reachability
- Investigating unsuccessful connectivity tests

### Domain Controller Configuration

The domain controller deployment required prerequisite verification and administrative configuration.

These activities provided practical experience identifying configuration problems and checking results before proceeding.

---

## 8. Skills Demonstrated

### Windows Server Administration

- Windows Server 2025
- Active Directory Domain Services
- Domain controller deployment
- Active Directory Users and Computers
- User account administration

### Networking

- TCP/IP configuration
- IPv4 addressing
- DNS fundamentals
- DHCP investigation
- VMware virtual networking

### Troubleshooting

- PowerShell diagnostics
- Windows Server configuration verification
- Connectivity testing
- Technical problem identification
- Configuration review

### Documentation

- Technical screenshot collection
- GitHub repository documentation
- Lab procedure recording
- Troubleshooting summaries

---

## 9. Related Project

The Active Directory environment was also used in a simulated IT service management workflow.

That project demonstrates Jira Service Management ticket handling, account provisioning, security verification, and ticket resolution.

[View IT Help Desk Ticketing Lab](https://github.com/calal00711-ops/IT-Help-Desk-Ticketing-Lab)

---

## Project Summary

This lab provided practical experience deploying and administering an Active Directory environment.

The project demonstrates foundational Windows Server administration, identity management, network configuration review, and technical troubleshooting.

All work was completed in a simulated environment for educational and professional development purposes.
