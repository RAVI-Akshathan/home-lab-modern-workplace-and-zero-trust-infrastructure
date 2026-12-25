# 07 · Windows Update Management

[Project overview](../../README.md)  ·  [Previous · Compliance & Conditional Access](../06-compliance-and-conditional-access/README.md)

I assigned three Intune profiles to the same device group, `sg-dev-update`. The update ring controls installation and restart timing, the feature update policy sets the Windows release, and the driver policy defines which drivers are approved automatically.

## 1. Set the installation and restart schedule

I configured `Win11-update-ring` to install updates during maintenance and keep restart warnings visible. I chose a shorter deadline for monthly quality updates than for feature updates.

| Setting | Quality updates | Feature updates |
| --- | --- | --- |
| Deferral | 0 days | 0 days |
| Deadline | 2 days | 7 days |

**Active hours run from 08:00 to 17:00.** I configured a one-day grace period and allowed automatic restarts before the deadline.

![Update ring running for quality and feature updates with zero deferral](../../images/updates/01-ring.png)

<details>
<summary>View the restart settings and group assignment</summary>

![Active hours, installation deadlines and assignment to sg-dev-update](../../images/updates/02-timing.png)

</details>

## 2. Target Windows 11 version 26H2

I set `w11-feature-update-bsl` to **Windows 11, version 26H2**, selected `Required` and configured an immediate rollout. Keeping the feature deferral at zero in the ring lets the dedicated profile control release availability without adding a second delay.

![Required feature update targeting Windows 11 version 26H2](../../images/updates/03-feature.png)

## 3. Automate recommended driver approvals

I configured `W11-driver-update` to approve recommended drivers automatically and make them available after **seven days**. The driver delay is independent of the two-day deadline for quality updates.

![Automatic approval of recommended drivers and seven-day delay](../../images/updates/04-drivers.png)

## 4. Verify the policy and the installed build

**In Intune**, I checked the device and user check-in status for the update ring. The report shows one successful check-in. Both update categories are marked `Running`.

![Successful check-in for Win11-update-ring](../../images/updates/05-success.png)

**On the workstation**, I opened **Windows Update → Advanced options → Configured update policies** and matched the maintenance schedule, restart notifications and zero-day quality deferral to the ring settings.

![Update policies as displayed in Windows Settings](../../images/updates/06-settings.png)

I then ran `winver`. The workstation reported **Windows 11 Enterprise 26H2, build 26300.10251**, matching the release selected in Intune and the build recorded in [the enrollment inventory](../../images/windows/16-intune.png).

![Windows 11 Enterprise version and build from winver](../../images/updates/07-winver.png)

## Microsoft Learn References

- [Intune · Update rings](https://learn.microsoft.com/en-us/intune/device-updates/windows/manage-update-rings)
- [Intune · Feature updates](https://learn.microsoft.com/en-us/intune/device-updates/windows/manage-feature-updates)
- [Intune · Driver updates](https://learn.microsoft.com/en-us/intune/device-updates/windows/configure-driver-update-policy)

---

[Project overview](../../README.md)  ·  [Previous · Compliance & Conditional Access](../06-compliance-and-conditional-access/README.md)
