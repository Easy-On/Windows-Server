# Changing a quota

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, expand **Quota Management** and click **Quotas**.
1. Double-click the quota.
1. In Quota Properties, under **Limit**, type the new limit and click **OK**.

## PowerShell

1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. Change the quota.

    ````powershell
    $path = '' # Between the quotes insert the local path of the folder
    Set-FsrmQuota -Path $path -Size 100MB
    ````

## References

[Set-FsrmQuota](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/set-fsrmquota)
