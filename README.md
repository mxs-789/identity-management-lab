# Active Directory User Management and Automated Onboarding Lab

Personal lab project by Minerva Sharma.

## Overview

I configured departmental users, security groups, and folder permissions
in Active Directory, then developed and tested a PowerShell workflow
to automate employee onboarding from a CSV.

## Environment

- Windows Server 2022 running in UTM on a Mac
- Active Directory Domain Services and DNS
- Domain: ad.minerva.com
- Departmental OUs: HR, Finance, and IT1
- Windows PowerShell

## Manual Configuration

- Configured two fictional users per department.
- Created departmental security groups and assigned users.
- Configured group-based folder permissions.
- Tested HR file creation and restricted access to Finance.

## PowerShell Automation

The onboarding workflow:

- Imports fictional employee records from CSV.
- Previews proposed accounts before creation.
- Checks for missing fields and duplicate usernames.
- Checks whether accounts already exist in Active Directory.
- Creates accounts in the appropriate OUs.
- Assigns departmental security groups.
- Prompts securely for temporary passwords.
- Records successful, skipped, and failed operations.

## Observed Test Results

| Test | Result |
|---|---|
| Three valid employee records | Accounts created successfully |
| Destination OUs and groups | Verified using Get-ADUser |
| Missing required information | Row skipped |
| Duplicate username in CSV | Row skipped |
| Username already present in AD | Row skipped |
| CSV log | Three successes and three skipped rows |

## Troubleshooting

HR initially inherited access to other departmental folders from
DepartmentShares. I limited the parent HR_Group permission to
"This folder only" and assigned Modify permission directly to HR.

I also corrected PowerShell syntax and duplicate-tracking logic,
then reran the validation tests.

## Evidence

- [Lab environment](week-01-foundations/)
- [Manual configuration and access tests](week-02-manual-access/)
- [PowerShell automation and verification](week-03-powershell/)

Screenshots were captured November 17–24, 2026.
The weekly folder names describe learning stages.

## Limitations

- This is a personal learning environment.
- Local folder tests do not independently verify SMB share permissions.
- Offboarding testing is not included in the current evidence.
- A partially configured account may remain if provisioning fails
  after account creation and requires inspection.

## Assistance

ChatGPT assisted with planning, code development, troubleshooting,
and documentation. I executed the commands and tested the results
in my virtual machine.
