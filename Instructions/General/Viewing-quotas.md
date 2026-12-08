# Viewing quotas

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, expand **Quota Management** and click **Quotas**.
1. In the context menu of **Quotas**, click **Refresh**.

## PowerShell

1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. List the quotas.

    ````powershell
    Get-FsrmAutoQuota
    Get-FsrmQuota
    ````

## References

[Get-FsrmQuota](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/get-fsrmquota)
