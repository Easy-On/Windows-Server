# Removing a DFS replication group

## Desktop experience

1. Open **DFS Management**.
1. In DFS Management, click **Replication**.
1. If the replication group is not listed, in the context menu of **Replication**, click **Add Replication Groups to Display...**. Click the replication group and click **OK**.
1. In the context menu of the replication group, click **Delete**.
1. In Confirm Delete Replication Group, click **Yes, delete the replication group, stop replicating all associated replicated folders, and delete all members of the replication group** and click **OK**.

## PowerShell

1. Open **Terminal**.
1. Remove the replication group.

    ````powershell
    $groupName = '' # Between the quotes insert the name of the replication group
    Remove-DfsReplicationGroup -GroupName $groupName -RemoveReplicatedFolders -Force
    ````

## References

[Remove-DfsReplicationGroup](https://learn.microsoft.com/en-us/powershell/module/dfsr/remove-dfsreplicationgroup)
