# 06 · Compliance & Conditional Access

[Project overview](../../README.md)  ·  [Previous · Endpoint Security](../05-endpoint-security/README.md)  ·  [Next · Windows Update Management](../07-windows-update/README.md)

**What does a user need to open SharePoint Online from a Windows browser?** I linked the device checks in Intune to the access policies in Entra ID. I then tested the scenario with the What If tool. The simulation showed that the user needs to complete MFA and use a compliant device.

## 1. Define a compliant Windows device

I assigned two policies to `sg-dev-all_win_devices`. The first evaluates Windows settings. The second uses the machine risk level reported by Microsoft Defender for Endpoint.

| Check | Requirement in the LAB |
| --- | --- |
| Device health | BitLocker, Secure Boot and code integrity required |
| Operating system | Minimum version `10.0.26100.0` |
| System security | Storage encryption, TPM, firewall, antivirus and antispyware required |
| Device risk | Defender for Endpoint machine risk at or below `Low` |

<details>
<summary>View the two policies and the Windows device group</summary>

![Windows health, version and security checks in comp-win-corporate-baseline](../../images/compliance/01-baseline.png)

![Maximum machine risk in comp-win-defender-risk](../../images/compliance/02-defender-risk.png)

![Windows group targeted by the compliance policy](../../images/compliance/03-group.png)

</details>

## 2. Verify compliance on the workstation

I opened **Device compliance** for `GPT-W11-43037`. Intune displayed **Compliant for all three policies**. The report lists the default policy alongside the two I created.

![Intune compliance results for the default policy, Windows baseline and Defender risk](../../images/compliance/04-compliant.png)

BitLocker illustrates how I connected the two phases. In [phase 5](../05-endpoint-security/README.md) I deployed the encryption policy and verified [recovery key backup](../../images/security/12-key-backup.png). Here I made BitLocker a compliance requirement so Entra could use the device status when evaluating access.

## 3. Combine identity and device checks

I enabled the MFA and compliant-device policies. I configured two further scenarios in `Report-only` mode to assess their impact on sign-ins before enforcing them.

![Two active policies and two in report-only mode in Entra ID](../../images/compliance/06-access.png)

| Policy | Scope or condition | Control |
| --- | --- | --- |
| CA-001 | In-scope users and resources from [phase 1](../01-identity-and-access/README.md) | Require MFA |
| CA-002 | Office 365 | Require a compliant device |
| CA-003 | Legacy Exchange ActiveSync and other legacy clients | Evaluate blocking access |
| CA-004 | Medium or high sign-in risk | Evaluate MFA and reauthentication every time |

<details>
<summary>View the grant control, client filters and sign-in conditions</summary>

![CA-002 requires the device to be marked as compliant](../../images/compliance/05-grant.png)

![Legacy client categories selected in CA-003](../../images/compliance/07-legacy.png)

![Medium and high sign-in risk levels selected in CA-004](../../images/compliance/08-risk.png)

![Sign-in frequency set to Every time in CA-004](../../images/compliance/09-session.png)

</details>

## 4. Simulate a SharePoint sign-in

In **Entra ID → Conditional Access → What If**, I selected a test user, Office 365 SharePoint Online, Windows and Browser. I used the results to check which grant controls applied to this combination.

<details>
<summary>View the inputs to the simulation</summary>

![SharePoint Online selected as the target application](../../images/compliance/12-workload.png)

![Windows and Browser in the What If sign-in conditions](../../images/compliance/10-client.png)

</details>

![What If identifies the two active controls for this SharePoint scenario](../../images/compliance/11-what-if.png)

In this simulation, CA-001 requires the user to complete MFA and CA-002 requires the device to be compliant. This gives support two distinct checks for a SharePoint request, one for the user in Entra and one for the workstation in Intune.

## Microsoft Learn References

- [Microsoft Entra · Device compliance](https://learn.microsoft.com/en-us/mem/intune/protect/create-conditional-access-intune)
- [Microsoft Entra · What If](https://learn.microsoft.com/en-us/entra/identity/conditional-access/what-if-tool)
- [Microsoft Entra · Report-only](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only)

---

[Project overview](../../README.md)  ·  [Previous · Endpoint Security](../05-endpoint-security/README.md)  ·  [Next · Windows Update Management](../07-windows-update/README.md)
