# Hybrid Identity Lab (**Active Directory + Microsoft Entra ID**)

![Azure](https://img.shields.io/badge/Microsoft-Azure-0078D4?logo=microsoftazure\&logoColor=white)

![Windows Server](https://img.shields.io/badge/Windows_Server-2022-0078D6?logo=windows\&logoColor=white)

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft-Entra_ID-0078D4?logo=microsoft\&logoColor=white)

## Architecture Diagram

**Hybrid Identity deployment using Microsoft Azure**

![Architecture](diagram.png)

---

# Project Overview

This project demonstrates the deployment of a **Hybrid Identity environment** using **Microsoft Azure**, **Windows Server 2022**, **Active Directory Domain Services (AD DS)**, **Microsoft Entra ID**, and **Microsoft Entra Connect Sync**.

The lab simulates a common **enterprise identity infrastructure** by integrating an on-premises **Active Directory environment** with **Microsoft Entra ID**.

The project follows a complete **enterprise Hybrid Identity deployment workflow**:

* **Azure infrastructure deployment**
* **Active Directory Domain Services installation**
* **DNS configuration**
* **Organizational Unit creation**
* **User and security group administration**
* **Group Policy implementation**
* **Microsoft Entra ID configuration**
* **Microsoft Entra Connect Sync**
* **Hybrid Microsoft Entra Join**
* **Deployment validation**

---

# Technologies Used

* **Microsoft Azure**
* **Microsoft Entra ID**
* **Microsoft Entra Connect Sync**
* **Azure Virtual Machines**
* **Azure Virtual Network**
* **Windows Server 2022**
* **Windows 11 Pro**
* **Active Directory Domain Services (AD DS)**
* **DNS Server**
* **Group Policy**
* **Remote Desktop (RDP)**
* **Windows Administration**

---

# Infrastructure Deployment

## 1. Azure Infrastructure Deployment

Provisioned the **Microsoft Azure infrastructure** required for the Hybrid Identity environment.

Configured:

* **Azure Subscription**
* **Resource Group**
* **Virtual Network**
* **Subnet**
* **Windows Server 2022 Virtual Machine**
* **Windows 11 Client Virtual Machine**

---

## 2. Active Directory Domain Services Installation

Installed and configured **Active Directory Domain Services** on the Windows Server virtual machine.

Configured:

* **Active Directory Domain Services**
* **DNS Server**
* **Domain Controller**
* **Active Directory Forest**
* **Domain: hybrid.lab**

---

## 3. Organizational Unit Configuration

Created an **Organizational Unit structure** following common enterprise administration practices.

Configured:

* **Users**
* **Groups**
* **Servers**
* **Workstations**

---

## 4. User and Security Group Administration

Created multiple **Active Directory test accounts** including:

* **John Smith**
* **Emily Davis**
* **Michael Brown**
* **Sarah Johnson**

Configured **security groups** including:

* **IT_Admins**
* **HR_Users**
* **Sales_Users**

---

## 5. Group Policy Configuration

Implemented **Group Policy Objects (GPOs)** to improve endpoint security and auditing.

Configured:

### USB Storage Restriction

Disabled **removable storage access** using Group Policy.

### Advanced Audit Policy

Configured:

* **Audit Logon**
* **Audit Logoff**

Validated successful **security auditing** using Event Viewer.

---

## 6. Microsoft Entra ID Configuration

Configured **Microsoft Entra ID** for Hybrid Identity integration.

Configured:

* **Microsoft Entra ID Tenant**
* **Global Administrator**
* **Identity synchronization**

---

## 7. Microsoft Entra Connect Sync

Configured **Microsoft Entra Connect Sync** to synchronize identities between **Active Directory** and **Microsoft Entra ID**.

Synchronization flow:

```text
Active Directory
        ↓
Microsoft Entra Connect Sync
        ↓
Microsoft Entra ID
```

Successfully synchronized:

* **Users**
* **Security Groups**

---

## 8. Hybrid Microsoft Entra Join

Configured **Hybrid Identity** for Windows client devices.

Validated:

* **Active Directory domain join**
* **Microsoft Entra synchronization**
* **Hybrid Microsoft Entra Joined device**

---

## 9. Deployment Verification

Verified successful deployment.

Confirmed the operation of:

* **Azure Resource Group**
* **Virtual Network**
* **Windows Server Domain Controller**
* **DNS Server**
* **Active Directory Domain Services**
* **Organizational Units**
* **Active Directory Users**
* **Security Groups**
* **Microsoft Entra Connect Sync**
* **Microsoft Entra ID synchronization**
* **Hybrid Microsoft Entra Joined Windows client**

---

# Skills Demonstrated

* **Microsoft Azure administration**
* **Azure networking**
* **Windows Server administration**
* **Active Directory Domain Services**
* **DNS administration**
* **Organizational Unit management**
* **User and Group administration**
* **Group Policy management**
* **Security auditing**
* **Microsoft Entra ID**
* **Microsoft Entra Connect Sync**
* **Hybrid Identity**
* **Identity synchronization**
* **Enterprise troubleshooting**

---

# Learning Outcomes

During this project I gained practical experience with:

* deploying **enterprise infrastructure** in Microsoft Azure
* building an **Active Directory forest**
* configuring **Organizational Units**
* managing **Active Directory users and security groups**
* implementing **Group Policy Objects**
* configuring **Advanced Audit Policies**
* integrating **Active Directory with Microsoft Entra ID**
* synchronizing identities using **Microsoft Entra Connect Sync**
* validating **Hybrid Microsoft Entra Joined devices**
* troubleshooting **authentication, DNS, and synchronization issues**

---

# Screenshots

## 1. Azure Resource Group and Virtual Machines

![Azure Infrastructure](screenshots/01-resource-group-and-vm.png)

---

## 2. Active Directory Domain Services Installation

![AD DS Installation](screenshots/02-active-directory-domain-services-installation.png)

---

## 3. Organizational Unit Structure

![Organizational Units](screenshots/03-organizational-unit-structure.png)

---

## 4. Active Directory Users

![Active Directory Users](screenshots/04-active-directory-users-created.png)

---

## 5. Security Groups

![Security Groups](screenshots/05-security-groups-and-membership.png)

---

## 6. Group Policy – USB Storage Restriction

![USB Storage Restriction](screenshots/06-group-policy-usb-storage-disabled.png)

---

## 7. Group Policy – Advanced Audit Policy

![Advanced Audit Policy](screenshots/07-group-policy-security-auditing.png)

---

## 8. Microsoft Entra ID Overview

![Microsoft Entra ID](screenshots/08-microsoft-entra-id-overview.png)

---

## 9. Microsoft Entra Connect Sync Configuration

![Microsoft Entra Connect Sync](screenshots/09-azure-ad-connect-configuration.png)

---

## 10. Synchronized Users

![Synchronized Users](screenshots/10-synchronized-users.png)

---

## 11. Synchronized Security Groups

![Synchronized Groups](screenshots/11-synchronized-groups.png)

---

## 12. Hybrid Microsoft Entra Joined Device

![Hybrid Microsoft Entra Joined](screenshots/12-hybrid-azure-ad-joined-device.png)

---

# Future Improvements

Possible future enhancements include:

* **Conditional Access**
* **Multi-Factor Authentication (MFA)**
* **Privileged Identity Management (PIM)**
* **Administrative Units**
* **Dynamic Groups**
* **Self-Service Password Reset (SSPR)**
* **Microsoft Intune integration**
* **Microsoft Defender for Identity**
* **Microsoft Graph PowerShell automation**
* **Identity Lifecycle Management**

---

# Summary

This project demonstrates the deployment of a complete **Hybrid Identity environment** using **Microsoft Azure**, **Active Directory Domain Services**, **Microsoft Entra ID**, and **Microsoft Entra Connect Sync**.

The lab covers **Azure infrastructure deployment**, **Active Directory administration**, **Organizational Unit management**, **Group Policy implementation**, **directory synchronization**, **Hybrid Microsoft Entra Join**, deployment validation, and enterprise identity management fundamentals.

The project provides practical experience with **enterprise Hybrid Identity solutions** commonly deployed in production environments and establishes a strong foundation for advanced **Microsoft identity, security, and cloud administration scenarios**.
