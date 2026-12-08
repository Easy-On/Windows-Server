# Configuring advanced audit policy in a group policy object

*Important:* This task is available in Group Policy Management only. There is no PowerShell cmdlet for the audit policy.

## Group Policy Management

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: \<Forest name\>**, **Domains**, **\<Domain name\>**, and click **Group Policy Objects**.
1. In the context menu of the group policy object, click **Edit**.
1. In Group Policy Management Editor, under **Computer Configuration**, expand **Policies**, **Windows Settings**, **Security Settings**, **Local Policies**, and click **Security Options**.
1. In the right pane, double-click **Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings**.
1. In the properties, activate **Define this policy setting**, click **Enabled**, and click **OK**.
1. Under **Security Settings**, expand **Advanced Audit Policy Configuration**, **Audit Policies**, and click the category, for example **Object Access**.
1. In the right pane, double-click the subcategory, for example **Audit File System**.
1. In the properties of the subcategory, activate **Configure the following audit events** and activate **Success**, **Failure**, or both. Click **OK**.
1. Close **Group Policy Management Editor**.

## References

[Advanced security audit policy settings](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-security-audit-policy-settings)
