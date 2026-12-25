# Modern Workplace Zero Trust LAB

## Overview

I deployed a Windows 11 Enterprise workstation with Windows Autopilot and managed it through Microsoft Intune. I used a standard account for daily work and activated the Intune Administrator role through Microsoft Entra Privileged Identity Management for a support request.

The main question was whether a user signing in to **SharePoint Online** from a Windows browser would need both multifactor authentication (MFA) and a compliant device. Microsoft Entra's **What If** simulation identified both requirements. The workstation met **all three Intune compliance policies**, including the policy that evaluates machine risk in Microsoft Defender for Endpoint.

[View the SharePoint test](docs/06-compliance-and-conditional-access/README.md) · [Check device compliance](images/compliance/04-compliant.png) · [See the BitLocker backup record](images/security/12-key-backup.png)

## Architecture Diagram

```mermaid
flowchart TD
    AP["Windows Autopilot"] -->|Provisions| PC["Windows 11 Enterprise"]
    IM["Microsoft Intune"] -->|Apps and security policies| PC
    PC -->|Device health| DC["Intune compliance"]
    MD["Defender for Endpoint"] -->|Machine risk| DC
    DC -->|Compliance status| CA["Entra Conditional Access"]
    ID["Microsoft Entra ID"] -->|User and MFA| CA
    CA -->|Access requirements| SP["SharePoint Online"]
```

The diagram follows the signals used in the SharePoint scenario. Intune evaluates the workstation's configuration and machine risk. Conditional Access combines the resulting compliance status with the user's authentication requirements.

## Tech Stack & Core Competencies

| Area | Technologies and responsibilities |
| --- | --- |
| Identity and access | Microsoft Entra ID, dynamic groups, group-based licensing, MFA, PIM and Conditional Access |
| Endpoint management | Windows 11 Enterprise on VMware, Windows Autopilot, Microsoft Intune and PowerShell |
| Application delivery | Win32 packaging, MSI detection rules, Microsoft Store and Company Portal |
| Endpoint security | Microsoft Defender for Endpoint, BitLocker, Windows LAPS, firewall and compliance policies |
| Windows servicing | Update rings, feature update targeting and driver approval policies |

## Key Achievements & Implementation Steps

Each phase documents the configuration, the reason for it and the checks I performed on the same Windows 11 workstation.

| Phase | Result |
| --- | --- |
| [01 · Identity & Access Management](docs/01-identity-and-access/README.md) | Verified inherited Microsoft 365 E5 licensing and activated the Intune Administrator role for a test ticket with a two-hour limit. |
| [02 · Windows Autopilot](docs/02-windows-autopilot/README.md) | Enrolled the virtual machine and matched its hostname across Windows, Entra ID and Intune. |
| [03 · Device Configuration](docs/03-device-configuration/README.md) | Verified six profiles and checked OneDrive folder redirection settings on the workstation. |
| [04 · Application Management](docs/04-application-management/README.md) | Confirmed three required apps were installed and made VLC available through Company Portal. |
| [05 · Endpoint Security](docs/05-endpoint-security/README.md) | Verified Defender onboarding, firewall status, BitLocker recovery key backup and the Windows LAPS rotation schedule. |
| [06 · Compliance & Conditional Access](docs/06-compliance-and-conditional-access/README.md) | Checked device compliance and simulated a SharePoint sign-in with two active access policies. |
| [07 · Windows Update](docs/07-windows-update/README.md) | Set update deadlines, automated recommended driver approvals and matched the installed Windows 11 release to the 26H2 target. |

## Validation

The two reports below show how the workstation's security state relates to the user's access requirements.

**Intune device compliance.** The workstation passed the default policy, the Windows compliance policy and the Defender machine risk check.

![Intune showing three compliant policies for the workstation](images/compliance/04-compliant.png)

**Microsoft Entra What If.** For the selected user accessing SharePoint Online from a Windows browser, the simulation returned both MFA and a compliant-device requirement.

![What If identifying the MFA and compliant-device policies](images/compliance/11-what-if.png)

---

*Personal LAB · December 2026 · Screenshots are cropped and redacted. The generated hostname and group names connect the same deployment across consoles.*
