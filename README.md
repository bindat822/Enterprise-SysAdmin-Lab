# Enterprise Windows Server & VMware Virtualization Lab

![Windows Server](https://img.shields.io/badge/Windows%20Server-2019%2F2022-0078D6?style=for-the-badge&logo=windows-server&logoColor=white)
![VMware ESXi](https://img.shields.io/badge/VMware-ESXi%20%2F%20vCenter-60B246?style=for-the-badge&logo=vmware&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1%20%2F%207.x-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Veeam](https://img.shields.io/badge/Veeam-Backup%20%26%20Replication-00B050?style=for-the-badge&logo=veeam&logoColor=white)

## 📌 Project Overview
This project documents the design, deployment, and configuration of an enterprise-grade virtualized infrastructure lab built on **VMware vSphere/ESXi** and **Windows Server 2019/2022**. 

The goal of this project is to simulate a production-ready enterprise environment featuring:
- **Active Directory Domain Services (AD DS)** infrastructure.
- **Group Policy Objects (GPO)** for centralized security and desktop configuration.
- **Automated User Provisioning** using custom PowerShell scripts.
- **High Availability & Disaster Recovery** strategies using **Veeam Backup & Replication**.

---

## 🏗️ Network Architecture & Infrastructure Diagram

```text
                               +----------------------------------+
                               |     pfSense / Router / Gateway   |
                               |          192.168.1.1/24          |
                               +----------------+-----------------+
                                                |
                                                | Trunk (802.1Q)
                                                |
                             +------------------+------------------+
                             |      VMware ESXi 7.0/8.0 Host       |
                             |         IP: 192.168.1.100/24        |
                             +------------------+------------------+
                                                |
               +--------------------------------+--------------------------------+
               |                                |                                |
    [VLAN 10 - Management]           [VLAN 20 - Servers]             [VLAN 30 - Clients]
               |                                |                                |
   +-----------+-----------+      +-------------+-------------+      +-----------+-----------+
   |   vCenter Server Appliance    |   Primary DC (DC01-AD01)    |   |  Windows 11 Workstation   |
   |     IP: 192.168.10.10     |      |    IP: 192.168.20.10     |   |     (Domain Joined)       |
   +-----------------------+      |    Roles: AD DS, DNS      |   +-----------------------+
                                  +-------------+-------------+
                                                |
                                  +-------------+-------------+
                                  |  Secondary DC (DC02-AD02)  |
                                  |    IP: 192.168.20.11      |
                                  |    Roles: AD DS, DHCP     |
                                  +-------------+-------------+
                                                |
                                  +-------------+-------------+
                                  |   FS01 (File & Print)     |
                                  |    IP: 192.168.20.20      |
                                  | Roles: SMB Shares, GPO Target |
                                  +-------------+-------------+
```

---

## ⚙️ Core Infrastructure Configurations

### 1. Active Directory Domain Services (AD DS)
- **Domain Name**: `corp.internal`
- **Forest Functional Level**: Windows Server 2016 / 2019
- **Organizational Unit (OU) Structure**:
  ```text
  corp.internal/
  ├── Corp_Objects/
  │   ├── Administration/
  │   │   ├── Users
  │   │   └── Groups
  │   ├── IT_Department/
  │   │   ├── Users
  │   │   ├── Groups
  │   │   └── Computers
  │   ├── HR_Department/
  │   ├── Sales_Department/
  │   └── Servers/
  │       ├── DomainControllers
  │       ├── FileServers
  │       └── MemberServers
  ```

### 2. Group Policy Objects (GPO) Deployment
- **Security Baseline GPO**:
  - Enforced password complexity (min 12 chars, account lockout after 5 failed attempts).
  - Disabled SMBv1 protocol enterprise-wide.
  - Configured Windows Firewall domain profiles via GPO.
- **User Environment GPO**:
  - Automated drive mapping (Shared Drive `S:\`, Department Drive `P:\`) using Item-Level Targeting.
  - Deployed software packages (.msi) via Startup Scripts.
  - Enforced screen lock timeout (10 minutes) and wallpaper branding.

---

## 📜 PowerShell Automation Scripts

### `New-ADUsersFromCSV.ps1`
Automates bulk creation of Active Directory users from a CSV template with default password generation, OU placement, and group assignment.

```powershell
<#
.SYNOPSIS
    Automated User Provisioning Script for Active Directory.
.DESCRIPTION
    Reads a CSV file containing user details and creates AD accounts in specified OUs.
#>

Import-Module ActiveDirectory

$csvPath = ".\users_import.csv"
$userData = Import-Csv -Path $csvPath

foreach ($user in $userData) {
    $firstname = $user.FirstName
    $lastname  = $user.LastName
    $username  = $user.Username
    $ouPath    = $user.OUPath
    $department= $user.Department
    $password  = ConvertTo-SecureString "P@ssword2026!" -AsPlainText -Force

    if (-not (Get-ADUser -Filter "SamAccountName -eq '$username'")) {
        New-ADUser `
            -SamAccountName $username `
            -UserPrincipalName "$username@corp.internal" `
            -Name "$firstname $lastname" `
            -GivenName $firstname `
            -Surname $lastname `
            -Department $department `
            -Path $ouPath `
            -AccountPassword $password `
            -Enabled $true `
            -ChangePasswordAtLogon $true
        
        Write-Host "[SUCCESS] Created user $username in $ouPath" -ForegroundColor Green
    } else {
        Write-Host "[WARNING] User $username already exists!" -ForegroundColor Yellow
    }
}
```

---

## 💾 Backup & Disaster Recovery Strategy (Veeam)

- **Backup Infrastructure**:
  - Installed **Veeam Backup & Replication 12/12.1** connected to vCenter Server.
  - Configured Hardened Repository (Linux-based / Local Storage) for immutable backups.
- **Backup Jobs**:
  - **Daily Incremental Backup**: Scheduled at 11:00 PM (Retention: 14 days).
  - **Weekly Full Backup**: Active Synthetic Full on Saturdays.
- **Disaster Recovery Testing**:
  - Verified **Instant VM Recovery** for Domain Controller (`DC01`) with recovery time < 3 minutes.
  - Tested File-Level Recovery for accidentally deleted files on `FS01`.

---

## 🛠️ Tech Stack & Tools Used
- **Hypervisor**: VMware ESXi 7.0u3 / vCenter 7.0
- **Server OS**: Windows Server 2019 / 2022 Datacenter
- **Client OS**: Windows 11 Enterprise
- **Directory Services**: Active Directory DS, DNS, DHCP, GPO
- **Backup Solution**: Veeam Backup & Replication v12
- **Automation**: PowerShell 5.1 / 7.x, PowerCLI
- **Networking**: Virtual Switches (vSwitch), Port Groups, VLAN Tagging (802.1Q)

---

## 🚀 How to Replicate This Lab

1. **Prerequisites**:
   - Minimum Hardware: 32GB+ RAM, 8-Core CPU, 512GB+ SSD Storage.
   - ISOs needed: VMware ESXi, Windows Server 2022 ISO, Windows 11 ISO.
2. **Setup Steps**:
   - Install ESXi on bare metal / VMware Workstation.
   - Create Virtual Switches and Port Groups (`VLAN 10`, `VLAN 20`, `VLAN 30`).
   - Create VM for Primary DC (`DC01`), install Windows Server 2022, promote to Domain Controller (`corp.internal`).
   - Execute `scripts/New-ADUsersFromCSV.ps1` to populate OUs and Users.
   - Set up `FS01` for File Server roles and configure GPO drive mapping.
   - Deploy Veeam Backup & Replication VM and configure backup jobs.
