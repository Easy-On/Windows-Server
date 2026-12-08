# Viewing the active target of a DFS folder

## Desktop experience

1. Open **File Explorer**.
1. In File Explorer, type the namespace path, for example **\\\\\<Domain name\>\\\<Namespace name\>**, in the address bar and press ENTER.
1. Navigate to the DFS folder.
1. In the context menu of the DFS folder, click **Properties**.
1. In the folder properties, click the tab **DFS**.
1. Read the active target in **Referral list**.

## PowerShell

1. Open **Terminal**.
1. Retrieve the folder targets and the client referral.

    ````powershell
    <#
        Between the quotes insert the path of the DFS folder, e.g.
        \\ad.adatum.com\Company Data\Departments\IT
    #>
    $path = ''

    Get-DfsnFolderTarget -Path $path
    dfsutil.exe diag viewdfsdirs $path
    ````

    *Note:* The list of folder targets shows all targets. Which target a client uses depends on its Active Directory site.

## References

[Get-DfsnFolderTarget](https://learn.microsoft.com/en-us/powershell/module/dfsn/get-dfsnfoldertarget)
