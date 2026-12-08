# Connecting File Server Resource Manager to a server

## Desktop experience

1. Open **File Server Resource Manager**.
1. In File Server Resource Manager, in the left pane, in the context menu of **File Server Resource Manager**, click **Connect to Another Computer...**
1. In Connect to Another Computer, click **Another computer**, type the name of the file server, and click **OK**.

## PowerShell

The cmdlets of the module **FileServerResourceManager** have no parameter for a remote computer. Therefore, execute them in a remote PowerShell session.

1. Open **Terminal**.
1. Open a remote PowerShell session to the file server.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the file server
    Enter-PSSession -ComputerName $computerName
    ````

1. After you executed the cmdlets, exit the remote PowerShell session.

    ````powershell
    Exit-PSSession
    ````

## References

[FileServerResourceManager Module](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/)
