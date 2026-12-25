# Modern Workplace Zero Trust LAB

## Overview

I deployed a Windows 11 Enterprise workstation with Windows Autopilot and managed it through Microsoft Intune. I used a standard account for daily work and activated the Intune Administrator role through Microsoft Entra Privileged Identity Management for a support request.

The main question was whether a user signing in to **SharePoint Online** from a Windows browser would need both multifactor authentication (MFA) and a compliant device. Microsoft Entra's **What If** simulation identified both requirements. On the workstation, Intune reported **all three compliance policies as compliant**, including the policy that checks Microsoft Defender for Endpoint risk.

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
