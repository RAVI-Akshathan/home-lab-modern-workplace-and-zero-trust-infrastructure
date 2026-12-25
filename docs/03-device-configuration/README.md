# 03 · Device Configuration

[Project overview](../../README.md)  ·  [Previous · Windows Autopilot & Enrollment](../02-windows-autopilot/README.md)  ·  [Next · Application Management](../04-application-management/README.md)

Once the workstation appeared in Intune, I split its configuration into six profiles. This let me trace a setting such as the inactivity timer back to one profile and check it independently of browser or storage settings.

## 1. Read the device report

Intune showed **six distinct profiles across nine successful rows**. Edge, session lock and removable storage each have a system row and a user row. The other three profiles appear once each. All nine rows refer to the same workstation.

![Six profile names in the Intune device configuration report](../../images/policies/07-profiles.png)

## 2. Limit unattended access and removable storage

I configured the Windows device group to lock an inactive session after **600 seconds**, or ten minutes.

![Ten-minute inactivity limit and device group assignment](../../images/policies/01-lock.png)

I enabled two controls for removable disks to deny **read and execute** access.

![Removable disk read and execute restrictions](../../images/policies/02-storage.png)

## 3. Check OneDrive from the user session

I blocked personal OneDrive sync and configured Known Folder Move for Desktop, Documents and Pictures. I then compared the policy with the local values.

![OneDrive policy for personal accounts and the three known folders](../../images/policies/04-onedrive.png)

![Local values for known folders, silent account setup and Files On-Demand](../../images/policies/05-registry.png)

The Desktop, Documents and Pictures flags were all set to `1`. I also checked that `SilentAccountConfig` and `FilesOnDemandEnabled` were enabled.

## 4. Standardize the session and review local administrators

Edge restores the last session on startup. I set the home button URL to Microsoft 365 and specified separate images for the desktop and lock screen.

<details>
<summary>Inspect Edge and personalization</summary>

![Edge startup action and home page URL](../../images/policies/03-edge.png)

![Desktop and lock screen settings with source addresses hidden](../../images/policies/06-personalization.png)

</details>

Intune reported success for `sec-win-localadmins`. I queried the built-in Administrators group by SID so I could use the same command across Windows display languages.

```powershell
Get-LocalGroupMember -SID 'S-1-5-32-544'
```

## Microsoft Learn References

- [Intune · Settings catalog](https://learn.microsoft.com/en-us/intune/intune-service/configuration/settings-catalog)

---

[Project overview](../../README.md)  ·  [Previous · Windows Autopilot & Enrollment](../02-windows-autopilot/README.md)  ·  [Next · Application Management](../04-application-management/README.md)
