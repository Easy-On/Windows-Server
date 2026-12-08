# Configuring audit policy in a group policy object

*Important:* This task is available in Group Policy Management only. There is no PowerShell cmdlet for the audit policy.

## Group Policy Management

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: \<Forest name\>**, **Domains**, **\<Domain name\>**, and click **Group Policy Objects**.
1. In the context menu of the group policy object, click **Edit**.
1. In Group Policy Management Editor, under **Computer Configuration**, expand **Policies**, **Windows Settings**, **Security Settings**, **Local Policies**, and click **Audit Policy**.
1. Double-click the audit policy, for example **Audit object access**.
1. In the properties of the audit policy, activate **Define these policy settings** and activate **Success**, **Failure**, or both. Click **OK**.

    Repeat the last 2 steps for every audit policy.

1. Close **Group Policy Management Editor**.

## References

[Audit Policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/basic-security-audit-policy-settings)
