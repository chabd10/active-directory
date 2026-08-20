# Lab Architecture

## Environment

This lab uses two virtual machines in VirtualBox:

- `DC01` — Windows Server 2025 domain controller
- `CLIENT01` — Windows 11 domain-joined client
- Active Directory domain — `corp.lab`

`DC01` provides Active Directory Domain Services (AD DS) and DNS. `CLIENT01` is used to test domain login, Group Policy, mapped-drive access, and file permissions from an employee perspective.

## Active Directory Structure

```text
corp.lab
├── Employees
├── IT
└── Groups
```

The Organizational Units (OUs) organize users and groups. Security groups are used to assign access instead of assigning permissions directly to individual users.

## Security Groups and Access

| Group | Access |
|---|---|
| `Sales-ReadOnly` | Read access to `SalesData` |
| `Sales-Edit` | Edit access to `SalesData` and the mapped `S:` drive |
| `IT-Admins` | IT administration test group |

## File Share

The shared resource is:

```text
\\DC01\SalesData
```

Both NTFS permissions and share permissions were configured. When users access the folder through the network, the more restrictive permission applies.

## Group Policy

Three Group Policy Objects (GPOs) were configured:

1. Domain password policy
2. Desktop and Start Menu restriction policy
3. Group-targeted mapped `S:` drive for `Sales-Edit`

## Validation

The lab was validated from `CLIENT01` using domain users. The tests confirmed domain login, enforced restrictions, and successful access to the mapped `S:` drive.
