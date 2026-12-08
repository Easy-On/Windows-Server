# Creating a DFS replication group

*Important:* The role service **DFS Replication** must be installed on all members.

## Desktop experience

1. Open **DFS Management**.
1. In DFS Management, in the context menu of **Replication**, click **New Replication Group...**
1. In New Replication Group Wizard, on page Replication Group Type, select **Multipurpose replication group** and click **Next >**.
1. On page Name and Domain, in **Name of replication group**, type the name and click **Next >**.
1. On page Replication Group Members, click **Add...**
1. In Select Computers, type the names of the members separated by semicolons and click **OK**. Click **Next >**.
1. On page Topology Selection, select the topology, for example **Full mesh**, and click **Next >**.
1. On page Replication Group Schedule and Bandwidth, select **Replicate continuously using the specified bandwidth**, ensure **Full** is selected, and click **Next >**.
1. On page Primary Member, click the member with the original content and click **Next >**.
1. On page Folders to Replicate, click **Add...**
1. In Add Folder to Replicate, click **Browse...**, select the folder on the primary member, and click **OK** twice. Repeat this step for every folder to replicate.
1. On page Folders to Replicate, click **Next >**.
1. On each page Local Path of \<Folder\> on Other Members, click **Edit...**, click **Enabled**, click **Browse...**, select or create the local folder, and click **OK**. Click **Next >**.
1. On page Review Settings and Create Replication Group, click **Create**.
1. On page Confirmation, click **Close**.
1. In the message box Replication Delay, click **OK**.

## PowerShell

1. Open **Terminal**.
1. Create the replication group with two members and one replicated folder.

    ````powershell
    $groupName = '' # Between the quotes insert the name of the replication group
    $folderName = '' # Between the quotes insert the name of the replicated folder
    $primaryMember = '' # Between the quotes insert the name of the primary member
    $otherMember = '' # Between the quotes insert the name of the other member
    $primaryPath = '' # Between the quotes insert the local path of the folder on the primary member
    $otherPath = '' # Between the quotes insert the local path of the folder on the other member

    New-DfsReplicationGroup -GroupName $groupName
    Add-DfsrMember -GroupName $groupName -ComputerName $primaryMember, $otherMember
    Add-DfsrConnection `
        -GroupName $groupName `
        -SourceComputerName $primaryMember `
        -DestinationComputerName $otherMember
    New-DfsReplicatedFolder -GroupName $groupName -FolderName $folderName
    Set-DfsrMembership `
        -GroupName $groupName `
        -FolderName $folderName `
        -ComputerName $primaryMember `
        -ContentPath $primaryPath `
        -PrimaryMember $true `
        -Force
    Set-DfsrMembership `
        -GroupName $groupName `
        -FolderName $folderName `
        -ComputerName $otherMember `
        -ContentPath $otherPath `
        -Force
    ````

    *Note:* Repeat the commands **New-DfsReplicatedFolder** and **Set-DfsrMembership** for every additional replicated folder. **Add-DfsrConnection** creates a bidirectional connection by default.

## References

[Replication](https://learn.microsoft.com/en-us/windows-server/storage/dfs-replication/dfsr-overview)

[New-DfsReplicationGroup](https://learn.microsoft.com/en-us/powershell/module/dfsr/new-dfsreplicationgroup)
