# Configuring global object access auditing

*Important:* This task is available in Group Policy Management only. The advanced audit policy subcategory **Audit File System** must be enabled.

## Group Policy Management

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: \<Forest name\>**, **Domains**, **\<Domain name\>**, and click **Group Policy Objects**.
1. In the context menu of the group policy object, click **Edit**.
1. In Group Policy Management Editor, under **Computer Configuration**, expand **Policies**, **Windows Settings**, **Security Settings**, **Advanced Audit Policy Configuration**, **Audit Policies**, and click **Global Object Access Auditing**.
1. In the right pane, double-click **File system**.
1. In File system Properties, activate **Define this policy setting** and click **Configure**.
1. In Advanced Security Settings for Global File SACL, click **Add**.
1. In Auditing Entry for Global File SACL, click the link **Select a principal**.
1. In Select User, Computer, Service Account, or Group, under **Enter the object name to select**, type the name of the user or group and click **OK**.
1. In Auditing Entry for Global File SACL, in **Type**, select **Success**, **Fail**, or **All**.
1. Under **Permissions**, activate the permissions to audit and deactivate all others.
1. Click **OK**.
1. In Advanced Security Settings for Global File SACL, click **OK**.
1. In File system Properties, click **OK**.
1. Close **Group Policy Management Editor**.

## References

[Global Object Access Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-security-audit-policy-settings)
