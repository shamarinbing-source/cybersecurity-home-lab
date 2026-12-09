# Active Directory Healthcare Environment

## Project Overview

This project demonstrates the configuration and administration of a simulated Windows Server Active Directory environment designed around a healthcare organization.

The lab focuses on foundational Windows Server administration, Active Directory Domain Services (AD DS), organizational unit (OU) management, user account creation, and security group administration.

The objective was to build a structured domain environment that demonstrates how IT administrators organize users, computers, and access groups within an organization.

## Lab Environment

- **Platform:** Browser-based Windows Server lab simulator
- **Server Name:** DC01
- **Server Environment:** Windows Server 2025 simulation
- **Domain Name:** binglab.local
- **NetBIOS Name:** BINGLAB
- **Directory Service:** Active Directory Domain Services
- **DNS:** Configured during domain controller promotion

## Tasks Completed

### 1. Active Directory Installation
- Installed the Active Directory Domain Services role.
- Configured the server as a domain controller.
- Created a new forest named `binglab.local`.
- Configured DNS and Global Catalog options.

### 2. Organizational Unit Structure

Created a Healthcare organizational unit with the following structure:

```text
binglab.local
└── Healthcare
    ├── Users
    └── Computers
```

### 3. User Account Management

Created a fictional healthcare employee account:

- **Name:** Jordan A. Nurse
- **Username:** j.nurse
- **Location:** Healthcare → Users

### 4. Security Group Management

Created a security group with the following configuration:

- **Group Name:** Healthcare_Staff
- **Group Scope:** Global
- **Group Type:** Security

Added Jordan A. Nurse to the `Healthcare_Staff` group.

## Skills Demonstrated

- Windows Server administration
- Active Directory Domain Services
- Domain controller configuration
- DNS fundamentals
- Organizational Unit management
- User account provisioning
- Security group administration
- Basic identity and access management (IAM)
- Healthcare IT environment organization

## Project Evidence

Screenshots document the configuration process, including:

1. Windows Server roles and services
2. Active Directory domain configuration
3. Healthcare organizational unit
4. Healthcare Users and Computers sub-OUs
5. Jordan A. Nurse user account
6. Healthcare_Staff security group
7. Security group membership

## Security Considerations

This is a simulated lab environment using fictional employee information. The project demonstrates foundational identity and access management concepts. It does not represent a production healthcare network or contain real patient information.

## Project Outcome

Successfully built a simulated Active Directory domain environment, organized a healthcare department using organizational units, provisioned a user account, and assigned the user to a security group.

This project strengthened practical knowledge of Windows administration and foundational Active Directory management.
