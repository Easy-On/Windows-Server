# Applying quotas

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, in the left pane, expand **Quota Management** and click **Quotas**.
1. In the context menu of **Quotas**, click **Create Quota...**
1. In Create Quota, under **Quota path**, click **Browse...**, click the folder, and click **OK**.
1. Select **Create quota on path** to apply the quota to the folder, or **Auto apply template and create quotas on existing and new subfolders** to apply it to every subfolder.
1. In **Derive properties from this quota template (recommended)**, click the quota template and click **Create**.
1. In the context menu of **Quotas**, click **Refresh** to see the applied quotas.

## PowerShell

1. Open **Terminal**.
1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. Apply the quota template.

    ````powershell
    $path = '' # Between the quotes insert the local path of the folder
    $template = '' # Between the quotes insert the name of the quota template

    # Quota on the folder
    New-FsrmQuota -Path $path -Template $template

    # Auto-apply quota on all existing and new subfolders
    New-FsrmAutoQuota -Path $path -Template $template
    ````

1. List the applied quotas.

    ````powershell
    Get-FsrmAutoQuota
    Get-FsrmQuota
    ````

## References

[Create a Quota](https://learn.microsoft.com/en-us/windows-server/storage/fsrm/create-quota)

[New-FsrmQuota](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/new-fsrmquota)
