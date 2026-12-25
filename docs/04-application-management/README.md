# 04 · Application Management

[Project overview](../../README.md)  ·  [Previous · Device Configuration](../03-device-configuration/README.md)  ·  [Next · Endpoint Security](../05-endpoint-security/README.md)

I wanted a standard user to receive a core set of tools automatically and choose optional software from Company Portal. I compared the Windows app catalog in Intune with what the user actually saw.

## 1. Check the user experience

Company Portal shows **7-Zip, Company Portal and Google Chrome** as required and installed on the Windows 11 workstation.

![Three apps marked as required and installed on the VM](../../images/apps/08-installed.png)

## 2. Package Win32 apps and define detection

I packaged the Chrome Enterprise and 7-Zip MSI installers as `.intunewin` files. I used silent installation commands and configured Intune to detect each application by its MSI product code.

```bat
msiexec /i "GoogleChromeStandaloneEnterprise64.msi" /qn /norestart
msiexec /i "7z2606-x64.msi" /qn
```

For 7-Zip I set a minimum OS of Windows 10 20H2 and a disk space requirement of 350 MB.

![7-Zip requirements and MSI detection rule](../../images/apps/04-detection.png)

<details>
<summary>View the silent install commands in Intune</summary>

![Chrome Enterprise installation settings](../../images/apps/02-chrome.png)

![7-Zip installation settings](../../images/apps/03-zip.png)

</details>

## 3. Choose the app type and audience

| App | Deployment method | Configuration |
| --- | --- | --- |
| Company Portal | Microsoft Store | System context |
| Microsoft 365 Apps | 64-bit, Current Channel | Excel, OneNote, Outlook, PowerPoint, Teams and Word |
| Visual Studio Code | Win32, file detection | Available to `sg-usr-it` |

<details>
<summary>Inspect the Store app, Microsoft 365 suite and IT assignment</summary>

![Company Portal running in system context for installation](../../images/apps/05-portal.png)

![Excel, OneNote, Outlook, PowerPoint, Teams and Word on Current Channel](../../images/apps/06-suite.png)

![Visual Studio Code file rule and available assignment to the IT group](../../images/apps/07-code.png)

</details>

## 4. Offer VLC through Company Portal

I made VLC available as an optional application. From the standard user session, I verified that the VLC Media tile appeared in the **Apps** tab of Company Portal.

![VLC listed in Company Portal](../../images/apps/09-vlc.png)

## Microsoft Learn References

- [Intune · Win32 apps](https://learn.microsoft.com/en-us/mem/intune/apps/apps-win32-add)

---

[Project overview](../../README.md)  ·  [Previous · Device Configuration](../03-device-configuration/README.md)  ·  [Next · Endpoint Security](../05-endpoint-security/README.md)
