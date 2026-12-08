# Adding a DFS folder target

## Desktop experience

1. Open **DFS Management**.
1. In DFS Management, expand **Namespaces**, the namespace, and the parent folders, and click the folder.
1. In the context menu of the folder, click **Add Folder Target...**
1. In New Folder Target, in **Path to folder target**, type the UNC path of the share, for example **\\\\\<Server name\>\\\<Share name\>**, and click **OK**.
1. If the message box Replication appears, click **Yes** to create a replication group or **No** to skip it.

## PowerShell

1. Open **Terminal**.
1. Add the folder target.

    ````powershell
    <#
        Between the quotes insert the path of the folder in the namespace,
        e.g. \\ad.adatum.com\Company Data\Departments\Finance
    #>
    $path = ''
    <#
        Between the quotes insert the UNC path of the new folder target, e.g.
        \\VN2-SRV1\Finance
    #>
    $targetPath = ''

    New-DfsnFolderTarget -Path $path -TargetPath $targetPath
    ````

## References

[Add folder targets](https://learn.microsoft.com/en-us/windows-server/storage/dfs-namespaces/add-folder-targets)

[New-DfsnFolderTarget](https://learn.microsoft.com/en-us/powershell/module/dfsn/new-dfsnfoldertarget)
