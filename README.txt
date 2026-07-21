Hybrid Identity Lab (Active Directory + Microsoft Entra ID)
Architecture Diagram

(To be added)

Eraser AI Prompt
Create a professional Microsoft Azure Hybrid Identity architecture diagram.

Components:

- Azure Subscription
- Resource Group (RG-Hybrid-Identity-Lab)
- Virtual Network (10.0.0.0/16)
- Subnet (10.0.1.0/24)

- Windows Server 2022 Virtual Machine
    - Active Directory Domain Services
    - DNS Server
    - Domain: hybrid.lab
    - Microsoft Entra Connect Sync

- Windows 11 Client Virtual Machine
    - Domain Joined (hybrid.lab)
    - Hybrid Microsoft Entra Joined

- Microsoft Entra ID Tenant

Synchronization:

Active Directory
        ↓
Microsoft Entra Connect Sync
        ↓
Microsoft Entra ID

Secure communication inside Virtual Network.

Use official Microsoft Azure architecture icons.
Professional enterprise style.
Blue theme.
Project Overview

This project demonstrates the deployment of a Hybrid Identity environment using Microsoft Azure, Windows Server 2022, Active Directory Domain Services, Microsoft Entra ID, and Microsoft Entra Connect Sync.

The environment simulates a common enterprise identity infrastructure by integrating an on-premises Active Directory domain with Microsoft Entra ID.

The project includes user and group management, Group Policy configuration, directory synchronization, and hybrid identity integration.

Technologies Used
Microsoft Azure
Microsoft Entra ID
Microsoft Entra Connect Sync
Azure Virtual Machines
Azure Virtual Network
Windows Server 2022
Windows 11 Pro
Active Directory Domain Services (AD DS)
DNS
Group Policy
Remote Desktop (RDP)
Windows Administration
Infrastructure
Azure Infrastructure
Azure Resource Group
Azure Virtual Network
Azure Subnet
Windows Server 2022 VM
Windows 11 Client VM
Active Directory

Configured:

Active Directory Domain Services
DNS Server
Domain Controller
Domain:
hybrid.lab
Organizational Units

Created the following Organizational Units:

Users
Groups
Servers
Workstations
Active Directory Users

Created multiple test accounts, including:
(tutaj popraw userow)
John Smith
Anna Nowak
Michael Brown
Security Groups

Configured security groups including:

IT_Admins
HR_Users
Sales_Users
Group Policy Configuration

Implemented security policies including:

USB Storage Restriction

Disabled removable storage access through Group Policy.

Advanced Audit Policy

Configured:

Audit Logon
Audit Logoff

Verified successful event logging using Event Viewer.

Microsoft Entra ID

Configured:

Microsoft Entra ID tenant
Global Administrator
Identity synchronization
Microsoft Entra Connect Sync

Configured synchronization between:

Active Directory
        ↓
Microsoft Entra Connect Sync
        ↓
Microsoft Entra ID

Successfully synchronized:

Users
Groups
Hybrid Identity

Configured Hybrid Identity components including:

Windows client joined to Active Directory
Microsoft Entra synchronization
Hybrid Microsoft Entra Joined device (jeśli ukończyłeś ten etap)
Skills Demonstrated
Azure Infrastructure Deployment
Azure Networking
Active Directory Domain Services
DNS Administration
Organizational Units
User & Group Administration
Group Policy Management
Security Auditing
Microsoft Entra ID
Microsoft Entra Connect Sync
Identity Synchronization
Hybrid Identity
Windows Administration
Learning Outcomes

This project provided practical experience with:

Deploying enterprise infrastructure in Azure
Building an Active Directory forest
Managing users and security groups
Configuring Organizational Units
Implementing Group Policy Objects
Configuring Advanced Audit Policies
Integrating Active Directory with Microsoft Entra ID
Synchronizing identities using Microsoft Entra Connect Sync
Troubleshooting authentication, DNS, and synchronization issues
Screenshots
Screenshot	Description
01-resource-group-and-vm.png	Azure Resource Group and Windows Server deployment
02-active-directory-domain-services-installation.png	Active Directory Domain Services installation
03-organizational-unit-structure.png	Organizational Unit structure
04-active-directory-users-created.png	Active Directory users
05-security-groups-and-membership.png	Security groups and memberships
06-group-policy-usb-storage-disabled.png	USB storage restriction Group Policy
07-group-policy-security-auditing.png	Security auditing policy and Event Viewer
08-microsoft-entra-id-overview.png	Microsoft Entra ID overview
09-azure-ad-connect-configuration.png	Microsoft Entra Connect Sync configuration
10-synchronized-users.png	Synchronized users in Microsoft Entra ID
11-synchronized-groups.png	Synchronized groups in Microsoft Entra ID
12-hybrid-azure-ad-joined-device.png	Hybrid Microsoft Entra joined Windows client
Future Improvements

Future enhancements may include:

Conditional Access
Multi-Factor Authentication (MFA)
Privileged Identity Management (PIM)
Administrative Units
Dynamic Groups
Self-Service Password Reset (SSPR)
Microsoft Intune
Microsoft Defender for Identity
Microsoft Graph PowerShell automation
Identity Lifecycle Management
Summary

This project demonstrates the deployment of a realistic Hybrid Identity environment by integrating Active Directory Domain Services with Microsoft Entra ID using Microsoft Entra Connect Sync.

The lab covers Azure infrastructure deployment, Active Directory administration, Group Policy implementation, identity synchronization, and Hybrid Identity fundamentals commonly used in enterprise environments.


# Screenshots

## 1. Azure Resource Group and Virtual Machine

![01-resource-group-and-vm](screenshots/01-resource-group-and-vm.png)

---

## 2. Active Directory Domain Services Installation

![02-active-directory-domain-services-installation](screenshots/02-active-directory-domain-services-installation.png)

---

## 3. Organizational Unit Structure

![03-organizational-unit-structure](screenshots/03-organizational-unit-structure.png)

---

## 4. Active Directory Users

![04-active-directory-users-created](screenshots/04-active-directory-users-created.png)

---

## 5. Security Groups

![05-security-groups-and-membership](screenshots/05-security-groups-and-membership.png)

---

## 6. Group Policy – USB Storage Disabled

![06-group-policy-usb-storage-disabled](screenshots/06-group-policy-usb-storage-disabled.png)

---

## 7. Group Policy – Security Auditing

![07-group-policy-security-auditing](screenshots/07-group-policy-security-auditing.png)

---

## 8. Microsoft Entra ID Overview

![08-microsoft-entra-id-overview](screenshots/08-microsoft-entra-id-overview.png)

---

## 9. Microsoft Entra Connect Configuration

![09-azure-ad-connect-configuration](screenshots/09-azure-ad-connect-configuration.png)

---

## 10. Synchronized Users

![10-synchronized-users](screenshots/10-synchronized-users.png)

---

## 11. Synchronized Groups

![11-synchronized-groups](screenshots/11-synchronized-groups.png)

---

## 12. Hybrid Microsoft Entra Joined Device

![12-hybrid-azure-ad-joined-device](screenshots/12-hybrid-azure-ad-joined-device.png)




Hybrid-Identity-Lab/
│
├── README.md
│
├── screenshots/
│   ├── 01-resource-group-and-vm.png
│   ├── 02-active-directory-domain-services-installation.png
│   ├── 03-organizational-unit-structure.png
│   ├── 04-active-directory-users-created.png
│   ├── 05-security-groups-and-membership.png
│   ├── 06-group-policy-usb-storage-disabled.png
│   ├── 07-group-policy-security-auditing.png
│   ├── 08-microsoft-entra-id-overview.png
│   ├── 09-azure-ad-connect-configuration.png
│   ├── 10-synchronized-users.png
│   ├── 11-synchronized-groups.png
│   └── 12-hybrid-azure-ad-joined-device.png
│
└── architecture/
    └── hybrid-identity-diagram.png