# 02 · Windows Autopilot & Enrollment

[Project overview](../../README.md)  ·  [Previous · Identity & Access Management](../01-identity-and-access/README.md)  ·  [Next · Device Configuration](../03-device-configuration/README.md)

I deployed a Windows 11 virtual machine on VMware using Windows Autopilot. I followed the same device from hardware registration through its first managed session.

## 1. Separate join permission from automatic enrollment

I selected the same user group, `sg-usr-intune_enrollment`, for two settings. Each one answers a separate operational question.

| Setting | Value | What it controls |
| --- | --- | --- |
| Entra · Users may join devices to Microsoft Entra | `Selected` | Who can join a workstation to the directory in this scenario? |
| Intune · MDM user scope | `Some` | Which users are in scope for automatic device enrollment? |

I used `sg-dev-autopilot` to target devices with both the deployment profile and the Enrollment Status Page (ESP).

<details>
<summary>View the join and automatic enrollment settings</summary>

![Selected group for Entra join](../../images/windows/01-join-group.png)

![Entra join limited to the selected scope](../../images/windows/02-join-scope.png)

![Automatic MDM enrollment scoped to one group](../../images/windows/03-mdm.png)

</details>

## 2. Register the VM in Autopilot

During the Windows out-of-box experience (OOBE), I ran `Get-WindowsAutopilotInfo.ps1` in online mode with the group tag `Prod`. PowerShell reported one successful import. I then checked the Autopilot inventory and membership of `sg-dev-autopilot`.

![PowerShell reports one successful import and completed synchronization](../../images/windows/05-import.png)

![One device listed in the Autopilot group](../../images/windows/06-membership.png)

## 3. Assign the deployment profile

I configured a **user-driven** deployment. The user signs in during setup, Windows joins Microsoft Entra ID and the profile requests a standard user account. I used the naming template `GPT-W11-%RAND:5%` so that the resulting name could be checked in both portals.

<details>
<summary>Inspect the OOBE choices and included group</summary>

![User-driven Entra join, standard account and naming template](../../images/windows/09-profile.png)

</details>

I verified that the profile status changed to `Assigned` before continuing Windows setup.

![Profile status changed to Assigned](../../images/windows/08-assigned.png)

## 4. Follow setup through the Enrollment Status Page

For the `esp-w11` enrollment profile, I enabled progress tracking, set a **60-minute** timeout and required setup to complete before the user could access the desktop.

<details>
<summary>Inspect ESP targeting and settings</summary>

![ESP assigned to the Autopilot device group](../../images/windows/10-esp-scope.png)

![ESP progress, timeout and diagnostic settings](../../images/windows/11-esp-settings.png)

</details>

The VM completed device preparation and device setup while account setup was still running. The next checkpoint was Windows Hello, which confirmed that a PIN was ready for sign-in.

![Two completed device stages and account setup in progress](../../images/windows/12-esp-device.png)

<details>
<summary>View the Windows Hello confirmation</summary>

![Windows confirms that PIN sign-in is ready](../../images/windows/13-hello.png)

</details>

## 5. Verify the managed session

I ran the following read-only check in the user session.

```powershell
dsregcmd /status
```

The output showed `AzureAdJoined : YES` and `DomainJoined : NO`. The hostname `GPT-W11-43037` matched the deployment template.

![Local device state and generated hostname](../../images/windows/14-device-state.png)

In Entra ID, I matched the hostname to an enabled device with `Microsoft Entra joined` and `Microsoft Intune` in the MDM column.

![Device join type and MDM provider in Entra](../../images/windows/15-entra.png)

The Intune inventory lists the workstation as a corporate device managed by Intune. The OS version matches the one in Entra ID.

![Corporate device in the Intune inventory](../../images/windows/16-intune.png)

## Microsoft Learn References

- [Microsoft Entra join](https://learn.microsoft.com/en-us/entra/identity/devices/device-join-plan)
- [Intune · Automatic enrollment](https://learn.microsoft.com/en-us/mem/intune/enrollment/windows-enroll)
- [Windows Autopilot · Device groups](https://learn.microsoft.com/en-us/mem/autopilot/enrollment-autopilot)
- [Windows · dsregcmd](https://learn.microsoft.com/en-us/entra/identity/devices/troubleshoot-device-dsregcmd)
- [Intune · Compliance settings](https://learn.microsoft.com/en-us/mem/intune-service/protect/device-compliance-get-started)

---

[Project overview](../../README.md)  ·  [Previous · Identity & Access Management](../01-identity-and-access/README.md)  ·  [Next · Device Configuration](../03-device-configuration/README.md)
