# Creating a domain-based DFS namespace

*Important:* The role service **DFS Namespaces** must be installed on the namespace server.

## Desktop experience

1. Open **DFS Management**.
1. In DFS Management, in the context menu of **Namespaces**, click **New Namespace...**
1. In New Namespace Wizard, on page Namespace Server, in **Server**, type the name of the namespace server and click **Next >**.
1. On page Namespace Name and Settings, in **Name**, type the name of the namespace and click **Next >**.
1. On page Namespace Type, ensure **Domain-based namespace** and **Enable Windows Server 2008 mode** are selected and click **Next >**.
1. On page Review Settings and Create Namespace, click **Create**.
1. On page Confirmation, click **Close**.

## PowerShell

1. Open **Terminal**.
1. Create the namespace root and its folder on the namespace server.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the namespace server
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

    New-DfsnRoot `
        -TargetPath "\\$computerName\$namespaceName" `
        -Type DomainV2 `
        -Path "\\$domainName\$namespaceName"
    ````

## References

[Create a DFS namespace](https://learn.microsoft.com/en-us/windows-server/storage/dfs-namespaces/create-a-dfs-namespace)

[New-DfsnRoot](https://learn.microsoft.com/en-us/powershell/module/dfsn/new-dfsnroot)
