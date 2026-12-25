# 01 · Identity & Access Management

[Project overview](../../README.md)  ·  [Next · Windows Autopilot & Enrollment](../02-windows-autopilot/README.md)

I used the same directory to test three distinct decisions. Group membership determines who receives a license. Conditional Access evaluates sign-ins. Privileged Identity Management (PIM) controls when a technician can activate an administrative role.

## 1. Assign business access from directory attributes

I created test accounts in Microsoft Entra ID and compared manual assignment with dynamic membership. For Finance, an operator selects members. For HR, Entra evaluates the department recorded on each account.

| Group | Membership | Purpose |
| --- | --- | --- |
| `sg-usr-finance` | Assigned | Explicit selection by an administrator |
| `dyn-sg-user-hr` | `(user.department -eq "HR")` | HR accounts |
| `sg-lic-m365-e5` | `(user.companyName -eq "TeDO GPT")` | E5 licensing in the LAB |
| `sg-ca-mfa` | `(user.accountEnabled -eq true)` | Enabled accounts in scope for the MFA policy, subject to exclusions |

I validated the HR expression against a sample account, then checked group membership. The rule matched the sample and the group showed **two members**.

![HR rule validation returned a match](../../images/identity/02-hr-validation.png)

<details>
<summary>Compare the Finance settings and HR membership</summary>

![Finance security group with assigned membership](../../images/identity/01-finance.png)

![Two members in the dynamic HR group](../../images/identity/03-hr-members.png)

</details>

## 2. Verify the origin of the E5 license

I assigned Microsoft 365 E5 to `sg-lic-m365-e5` in the Microsoft 365 admin center. On a user’s **Licenses** page, I checked both the state and the assignment path. The row reads `Active` and `Inherited (sg-lic-m365-e5)`. This confirms that the membership rule and group assignment produced the expected result for that account.

![E5 license inherited from the licensing group](../../images/identity/05-inherited-e5.png)

<details>
<summary>View the company attribute rule</summary>

![Dynamic E5 membership based on companyName](../../images/identity/04-license-rule.png)

</details>

## 3. Require MFA through Conditional Access

I targeted `sg-ca-mfa` with `CA-001-Required-MFA`, excluded one administrative account and selected all resources. In **Grant**, I selected the multifactor authentication strength. I started in `Report-only`, then enabled the policy.

![Initial policy state in report-only mode](../../images/identity/13-report-only.png)

![The same policy after activation](../../images/identity/14-enabled.png)

<details>
<summary>View the authentication control and Authenticator registration</summary>

![Grant control set to require authentication strength](../../images/identity/12-auth-strength.png)

![Authenticator registration confirmed on a test account](../../images/identity/16-authenticator.png)

</details>

## 4. Activate Intune administration for one incident

I made two test users eligible for **Intune Administrator** in PIM. I set a two-hour activation limit and required Azure MFA, a justification and ticket information.

![PIM activation policy for the Intune Administrator role](../../images/identity/08-pim-controls.png)

For the test incident `INC-006`, I requested the role from **My roles**. I then checked **Active assignments** to confirm that the technician had an active Intune Administrator assignment.

![Active direct Intune Administrator assignment](../../images/identity/10-active.png)

<details>
<summary>Review the two eligible users and the test request</summary>

![Two eligible users in PIM](../../images/identity/07-eligible.png)

![Activation request referencing the test incident](../../images/identity/09-ticket.png)

</details>

## Microsoft Learn References

- [PIM · Role settings](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)
- [Conditional Access · Report-only](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only)

---

[Project overview](../../README.md)  ·  [Next · Windows Autopilot & Enrollment](../02-windows-autopilot/README.md)
