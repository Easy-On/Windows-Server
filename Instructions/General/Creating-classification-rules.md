# Creating classification rules

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, in the left pane, expand **Classification Management** and click **Classification Rules**.
1. In the context menu of **Classification Rules**, click **Create Classification Rule...**
1. In Create Classification Rule, in **Rule name**, type the name of the rule.
1. Click the tab **Scope**.
1. On the tab Scope, activate the checkboxes of the folder usage values to include.
1. Click the tab **Classification**.
1. On the tab Classification, under **Classification method**, click **Content Classifier**.
1. Under **Choose a property to assign to files**, click the property and, under **Specify a value**, click the value.
1. Under **Parameters**, click **Configure...**
1. In Configure Classification Parameters, in the table, in **Expression Type**, click the type, in **Expression**, type the expression, and click **OK**.
1. In Create Classification Rule, click **OK**.

## PowerShell

1. Open **Terminal**.
1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. Create the classification rule.

    ````powershell
    $name = '' # Between the quotes insert the name of the rule
    $property = '' # Between the quotes insert the name of the property
    $propertyValue = '' # Between the quotes insert the value to assign
    $contentString = '' # Between the quotes insert the string to look for
    $namespace = @() # Between the parentheses insert the quoted folder usage scopes, e.g. '[FolderUsage_MS=Group Files]'

    New-FsrmClassificationRule `
        -Name $name `
        -Namespace $namespace `
        -ClassificationMechanism 'Content Classifier' `
        -Property $property `
        -PropertyValue $propertyValue `
        -ContentString $contentString
    ````

## References

[Create Automatic Classification Rule](https://learn.microsoft.com/en-us/windows-server/storage/fsrm/create-automatic-classification-rule)

[New-FsrmClassificationRule](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/new-fsrmclassificationrule)
