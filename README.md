# Active Directory

A functional Active Directory lab built in VirtualBox to demonstrate Windows Server administration, user and access management, Group Policy, and structured troubleshooting.

## Environment

- Windows Server 2025 domain controller: `DC01`
- Windows 11 client: `CLIENT01`
- Active Directory domain: `corp.lab`
- Virtualization platform: VirtualBox

## What I Built

- Configured `DC01` as a domain controller with Active Directory Domain Services (AD DS), DNS, and a static IP address.
- Created an Active Directory OU structure:

```
corp.lab
├── Employees
├── IT
└── Groups
```

- Created test users and security groups:
  - `Sales-ReadOnly`
  - `Sales-Edit`
  - `IT-Admins`
- Configured NTFS and share permissions for `SalesData`, following least-privilege principles:
  - `Sales-ReadOnly` — read access
  - `Sales-Edit` — edit access
- Created and tested three Group Policy Objects (GPOs):
  - Domain password policy
  - Desktop and Start Menu restriction policy
  - Group-targeted mapped `S:` drive for `Sales-Edit`
- Joined `CLIENT01` to the `corp.lab` domain and tested access as a domain user.

## Validation

The lab was tested from the Windows 11 client:

- Domain user login confirmed on `CLIENT01`
- Start Menu/Run restriction successfully enforced
- `S:` drive mapped to `\\DC01\SalesData` for a `Sales-Edit` member
- Role-based access was tested using read-only and edit permissions

## Troubleshooting Highlights

During this project, I diagnosed and resolved several realistic issues:

- Resolved a Hyper-V/VirtualBox virtualization conflict (`VERR_NEM_VM_CREATE_FAILED`) by disabling Windows Memory Integrity and Hyper-V platform features.
- Corrected an AD CS/AD DS role-selection mistake after reviewing the prerequisite-check error.
- Diagnosed a failed domain join by testing connectivity and DNS, then identifying a VirtualBox network-adapter mismatch: the client was using NAT instead of the internal lab network.
- Used `gpresult /r` to verify Group Policy application and identified a difference between a legacy policy setting and the Windows 11 Settings interface.
- Used `net use` to confirm that the mapped drive policy was working when File Explorer had not yet refreshed.

## Screenshots

Screenshots and configuration evidence are available in the [`screenshots`](screenshots) folder.

## Skills Demonstrated

Active Directory · DNS · Group Policy · Windows Server · Windows 11 · NTFS permissions · Share permissions · VirtualBox · Network troubleshooting · Technical documentation
