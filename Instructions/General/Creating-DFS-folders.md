# Creating DFS folders

## Desktop experience

1. Open **DFS Management**.
1. In DFS Management, expand **Namespaces**.
1. If the namespace is not listed, in the context menu of **Namespaces**, click **Add Namespaces to Display...**. In Add Namespaces to Display, click the namespace and click **OK**.
1. In the context menu of the namespace or of the parent folder, click **New Folder...**
1. In New Folder, in **Name**, type the name of the folder.
1. To add a folder target, under **Folder targets**, click **Add...**
1. In Add Folder Target, in **Path to folder target**, type the UNC path of the share, for example **\\\\\<Server name\>\\\<Share name\>**, and click **OK**.
1. In New Folder, click **OK**.

## PowerShell

1. Open **Terminal**.
1. Create the DFS folder.

    ````powershell
    <#
        Between the quotes insert the path of the new folder in the namespace,
        e.g. \\ad.adatum.com\Company Data\Departments\Finance
    #>
    $path = ''
    # Between the quotes insert the UNC path of the folder target, e.g. \\VN1-SRV10\Finance
    $targetPath = ''

    New-DfsnFolder -Path $path -TargetPath $targetPath
    ````

    *Note:* The cmdlet requires a folder target. To create a folder without a folder target, use the desktop experience.

## References

[Create a folder in a DFS namespace](https://learn.microsoft.com/en-us/windows-server/storage/dfs-namespaces/create-a-folder-in-a-dfs-namespace)

[New-DfsnFolder](https://learn.microsoft.com/en-us/powershell/module/dfsn/new-dfsnfolder)
