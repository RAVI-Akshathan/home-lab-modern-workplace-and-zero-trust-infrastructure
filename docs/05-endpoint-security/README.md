# 05 · Endpoint Security

[Project overview](../../README.md)  ·  [Previous · Application Management](../04-application-management/README.md)  ·  [Next · Compliance & Conditional Access](../06-compliance-and-conditional-access/README.md)

I used Intune to deploy security policies to the Windows 11 workstation. I checked the device in Defender, reviewed the firewall in Windows Security and verified the local administrator password rotation schedule in Entra ID.

## 1. Check Defender for Endpoint onboarding

I located `GPT-W11-43037` in Defender. Under **Configuration management**, the six profiles from phase 3 appear alongside `edr-win-corporate-onboarding`. All seven entries show `Success`.

![Defender lists the VM and its EDR onboarding profile](../../images/security/01-edr.png)

<details>
<summary>Inspect Microsoft Defender Antivirus settings</summary>

I configured Microsoft Defender Antivirus with real-time monitoring, behavior monitoring and cloud protection. I selected the `High Plus` cloud block level.

</details>

## 2. Compare the firewall assignment with Windows

Intune lists `fw-win-corporate-baseline` as assigned. In Windows Security I verified that the domain, private and public firewalls were on. The public profile was active during the check.

![Firewall policy assignment in Intune](../../images/security/03-firewall.png)

![Windows Security shows the firewall enabled on all three network profiles](../../images/security/04-networks.png)

## 3. Protect the system drive with BitLocker

I deployed the `enc-win-corporate-bitlocker` encryption policy to Windows 11 through Intune. The device report shows **Success** for `GPT-W11-43037`, the workstation registered with Autopilot in phase 2.

![Intune confirms a successful BitLocker policy deployment](../../images/security/06-encryption.png)

I checked the BitLocker keys page for this workstation in Microsoft Entra ID. The entry for `Operating system drive` confirms that the recovery key was backed up on 25 December 2026.

![Entra ID records the BitLocker backup date for the operating system drive](../../images/security/12-key-backup.png)

I also required BitLocker in the Windows compliance policy. [The device report](../../images/compliance/04-compliant.png) shows that the workstation met this policy.

## 4. Manage the local administrator password with Windows LAPS

I configured a 24-character password, a maximum age of 30 days and backup to Entra ID. For the local administrator account, Entra shows a rotation on **25 December 2026** and the next one scheduled for **24 January 2027**. The interval matches the policy.

![Last and next rotation dates without the password](../../images/security/09-rotation.png)

<details>
<summary>Inspect LAPS configuration</summary>

![Windows LAPS backup destination, age and length](../../images/security/08-laps.png)

</details>

## 5. Configure the Windows security baseline

I configured the `sbl-win-corporate-hardening` baseline for the four devices in `sg-dev-all_win_devices`. I enabled Microsoft Defender SmartScreen and configured it to prevent users from bypassing website warnings.

<details>
<summary>Inspect SmartScreen settings and the target group</summary>

![SmartScreen and prevention of warning bypass for sites](../../images/security/10-smartscreen.png)

![Baseline review with four devices in the selected group](../../images/security/11-baseline.png)

</details>

## Microsoft Learn References

- [Intune · Reports](https://learn.microsoft.com/en-us/mem/intune-service/fundamentals/reports)
- [Intune · BitLocker](https://learn.microsoft.com/en-us/intune/device-configuration/endpoint-security/encrypt-bitlocker-windows)
- [Intune · Windows LAPS](https://learn.microsoft.com/en-us/intune/device-security/laps/overview)

---

[Project overview](../../README.md)  ·  [Previous · Application Management](../04-application-management/README.md)  ·  [Next · Compliance & Conditional Access](../06-compliance-and-conditional-access/README.md)
