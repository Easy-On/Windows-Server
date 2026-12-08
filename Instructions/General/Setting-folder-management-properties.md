# Setting folder management properties

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, in the left pane, expand **Classification Management**.
1. In the context menu of **Classification Properties**, click **Set Folder Management Properties...**
1. In Set Folder Management Properties, under **Property**, click the property, for example **Folder Usage** or **Access-Denied Assistance Message**.
1. Click **Add...**
1. In Add Value, under **Path**, click **Browse...**, click the folder, and click **OK**.
1. Select or type the value and click **OK**.

    Repeat the last 3 steps for every folder.

1. In Set Folder Management Properties, click **Close**.

## PowerShell

1. Open **Terminal**.
1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. Set the property.

    ````powershell
    $namespace = '' # Between the quotes insert the local path of the folder
    <#
        Between the quotes insert the name of the property, e.g. FolderUsage_MS
        or AccessDeniedMessage_MS
    #>
    $name = ''
    $value = '' # Between the quotes insert the value

    Set-FsrmMgmtProperty -Namespace $namespace -Name $name -Value $value
    ````

## References

[Set-FsrmMgmtProperty](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/set-fsrmmgmtproperty)
