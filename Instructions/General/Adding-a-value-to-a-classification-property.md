# Adding a value to a classification property

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, in the left pane, expand **Classification Management** and click **Classification Properties**.
1. In Classification Properties, double-click the property.
1. In Edit Local Classification Property, in the table at the bottom, click the row marked with an asterisk.
1. In the column **Value**, type the new value and click **OK**.

## PowerShell

1. Open **Terminal**.
1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. Add the value to the property.

    ````powershell
    $name = '' # Between the quotes insert the name of the property, e.g. FolderUsage_MS
    $value = '' # Between the quotes insert the new value

    $propertyDefinition = Get-FsrmClassificationPropertyDefinition -Name $name
    $propertyDefinition.PossibleValue += `
        New-FsrmClassificationPropertyValue -Name $value
    $propertyDefinition |
    Set-FsrmClassificationPropertyDefinition `
        -PossibleValue $propertyDefinition.PossibleValue
    ````

## References

[Create a Classification Property](https://learn.microsoft.com/en-us/windows-server/storage/fsrm/create-classification-property)

[Set-FsrmClassificationPropertyDefinition](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/set-fsrmclassificationpropertydefinition)
