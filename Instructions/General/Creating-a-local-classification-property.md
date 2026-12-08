# Creating a local classification property

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, in the left pane, expand **Classification Management** and click **Classification Properties**.
1. In the context menu of **Classification Properties**, click **Create Local Property...**
1. In Create Local Classification Property, in **Name**, type the name of the property.
1. Under **Property type**, select the type, for example **Single Choice**.
1. For choice types, in the table at the bottom, type the possible values in individual rows and click **OK**.

## PowerShell

1. Open **Terminal**.
1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. Create the property definition.

    ````powershell
    $name = '' # Between the quotes insert the name of the property
    $possibleValue = @() # Between the parentheses insert the quoted possible values separated by commas

    New-FsrmClassificationPropertyDefinition `
        -Name $name `
        -Type SingleChoice `
        -PossibleValue ($possibleValue | ForEach-Object {
            New-FsrmClassificationPropertyValue -Name $PSItem
        })
    ````

## References

[New-FsrmClassificationPropertyDefinition](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/new-fsrmclassificationpropertydefinition)
