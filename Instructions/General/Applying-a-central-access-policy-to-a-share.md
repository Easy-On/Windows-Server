# Applying a central access policy to a share

*Important:* The central access policy must be published to the file server using a group policy object. This task is available in the graphical user interface only.

## Desktop experience

1. Open **Server Manager**.
1. In Server Manager, click **File and Storage Services**, **Shares**.
1. In Shares, in the context menu of the share, click **Properties**.
1. In the share properties, click the page **Permissions** and click **Customize permissions...**
1. In Advanced Security Settings, click the tab **Central Policy**.

    If you do not see the tab **Central Policy**, wait for a few minutes, update the group policy, or restart the file server.

1. On the tab Central Policy, beside **Central Policy**, click **Change**. In the drop-down, click the policy. Beside **Applies to**, select the scope, for example **Files only**. Click **OK**.
1. In the share properties, click **OK**.

    A red banner **Expression evaluated to false** may appear on top of the dialog. Click **Cancel**.

## References

[Deploy a Central Access Policy](https://learn.microsoft.com/en-us/windows-server/identity/solution-guides/deploy-a-central-access-policy--demonstration-steps-)
