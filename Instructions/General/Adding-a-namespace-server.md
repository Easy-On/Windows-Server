# Adding a namespace server

*Important:* The role service **DFS Namespaces** must be installed on the new namespace server.

## Desktop experience

1. Open **DFS Management**.
1. In DFS Management, expand **Namespaces** and click the namespace.
1. In the context menu of the namespace, click **Add Namespace Server...**
1. In Add Namespace Server, in **Namespace server**, type the name of the server and click **OK**.
1. In DFS Management, click the tab **Namespace Servers** and verify that the server is listed.

## PowerShell

1. Open **Terminal**.
1. Create the share for the namespace on the new server and add the server as root target.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the new namespace server
    $domainName = '' # Between the quotes insert the domain name, e.g. ad.adatum.com
    $namespaceName = '' # Between the quotes insert the name of the namespace
    $localPath = "C:\DFSRoots\$namespaceName"

    Invoke-Command -ComputerName $computerName -ScriptBlock {
        New-Item -Path $using:localPath -ItemType Directory -Force
        New-SmbShare `
            -Name $using:namespaceName `
            -Path $using:localPath `
            -FullAccess 'Everyone'
    }

    New-DfsnRootTarget `
        -Path "\\$domainName\$namespaceName" `
        -TargetPath "\\$computerName\$namespaceName"
    ````

## References

[Add namespace servers to a domain-based DFS namespace](https://learn.microsoft.com/en-us/windows-server/storage/dfs-namespaces/add-namespace-servers-to-a-domain-based-dfs-namespace)

[New-DfsnRootTarget](https://learn.microsoft.com/en-us/powershell/module/dfsn/new-dfsnroottarget)
