# Configuring BranchCache hash publication in a group policy object

*Important:* This task is available in Group Policy Management only.

## Group Policy Management

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: \<Forest name\>**, **Domains**, **\<Domain name\>**, and click **Group Policy Objects**.
1. In the context menu of the group policy object, click **Edit**.
1. In Group Policy Management Editor, expand **Computer Configuration**, **Policies**, **Administrative Templates**, **Network**, and click **Lanman Server**.
1. In the right pane, double-click **Hash Publication for BranchCache**.
1. In Hash Publication for BranchCache, click **Enabled**. Under **Hash publication actions**, click **Allow hash publication only for shared folders on which BranchCache is enabled** or another option. Click **OK**.
1. Close **Group Policy Management Editor**.

## References

[Deploy BranchCache for Network Files](https://learn.microsoft.com/en-us/windows-server/networking/branchcache/deploy/deploy-branchcache-for-network-files)
