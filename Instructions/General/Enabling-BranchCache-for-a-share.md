# Enabling BranchCache for a share

*Important:* The role service **BranchCache for Network Files** must be installed on the file server.

## Desktop experience

1. Open **Server Manager**.
1. If necessary, add the file server to Server Manager.

    [Adding servers to Server Manager](./Adding-servers-to-Server-Manager.md)

1. In Server Manager, click **File and Storage Services**, **Shares**.
1. In Shares, in the context menu of the share, click **Properties**.
1. In the share properties, click the page **Settings**.
1. On the page Settings, activate **Allow caching of share** and **Enable BranchCache on the file share**, and click **OK**.

## PowerShell

1. Open **Terminal**.
1. Enable BranchCache for the share.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the file server
    $name = '' # Between the quotes insert the name of the share

    $cimSession = New-CimSession -ComputerName $computerName
    Set-SmbShare -Name $name -CachingMode BranchCache -CimSession $cimSession
    Remove-CimSession -CimSession $cimSession
    ````

    *Note:* With the caching mode **BranchCache**, offline files are not available for the share, but BranchCache is enabled.

## References

[Set-SmbShare](https://learn.microsoft.com/en-us/powershell/module/smbshare/set-smbshare)

[Deploy BranchCache for Network Files](https://learn.microsoft.com/en-us/windows-server/networking/branchcache/deploy/deploy-branchcache-for-network-files)
