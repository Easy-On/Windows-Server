# Configuring a conditional access entry on a folder

*Important:* Conditional access entries can be configured using the graphical user interface only. In PowerShell, you must use SDDL strings. Claim types and, for resource conditions, resource properties must exist.

## Desktop experience

1. Open **Server Manager**.
1. If necessary, add the file server to Server Manager.

    [Adding servers to Server Manager](./Adding-servers-to-Server-Manager.md)

1. In Server Manager, click **File and Storage Services**, **Shares**.
1. In Shares, in the context menu of the share, click **Properties**.
1. In the share properties, click the page **Permissions** and click **Customize permissions...**
1. In Advanced Security Settings, on the tab **Permissions**, to remove inherited permissions, click **Disable inheritance** and click **Convert inherited permissions into explicit permissions on this object**.
1. To create an entry, click **Add**. To change an entry, click the entry and click **Edit**.
1. In Permission Entry, to select the principal, click **Select a principal**, type the name of the user or group, and click **OK**.

    If the principal is a local account, click **Locations...** first and click the file server.

1. Under **Basic permissions**, activate the permissions.
1. Click **Add a condition** to add a condition row.
1. In the drop-downs of the row, from left to right, select the entries, for example **User**, **department**, **Equals**, **Value**, and type or select the value.

    For a resource condition, select **Resource** and the resource property. To combine rows, select **And** or **Or** in the drop-down between the rows. If a value of an existing condition shows incorrectly, select the value again.

1. Click **OK**.
1. In Advanced Security Settings, click **OK**.
1. In the share properties, click **OK**.

## References

[Dynamic Access Control: Scenario Overview](https://learn.microsoft.com/en-us/windows-server/identity/solution-guides/dynamic-access-control--scenario-overview)
