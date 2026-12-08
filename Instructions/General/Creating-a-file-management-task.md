# Creating a file management task

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, in the left pane, click **File Management Tasks**.
1. In the context menu of **File Management Tasks**, click **Create File Management Task...**
1. In Create File Management Task, on the tab General, in **Task name**, type the name of the task.
1. Click the tab **Scope** and activate the checkboxes of the folder usage values to include.
1. Click the tab **Action**.
1. On the tab Action, in **Type**, click the action, for example **File expiration**, and, in **Expiration directory**, click **Browse...** to select or create the target folder.
1. Click the tab **Condition**.
1. On the tab Condition, under **Property conditions**, click **Add...**, select the property, the operator, and the value, and click **OK**.
1. Activate the conditions based on file age and type the number of days.
1. Click the tab **Schedule**.
1. On the tab Schedule, in **Run at**, type the time, activate the checkboxes of the days, and click **OK**.

## PowerShell

1. Open **Terminal**.
1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. Create the file management task.

    ````powershell
    $name = '' # Between the quotes insert the name of the task
    $expirationFolder = '' # Between the quotes insert the local path of the expiration folder
    $property = '' # Between the quotes insert the name of the property
    $namespace = @() # Between the parentheses insert the quoted folder usage scopes, e.g. '[FolderUsage_MS=Group Files]'

    New-Item -Type Directory -Path $expirationFolder -Force
    $schedule = New-FsrmScheduledTask -Weekly Saturday -Time 07:00:00
    $action = New-FsrmFmjAction -Type Expiration -ExpirationFolder $expirationFolder
    $condition = @(
        New-FsrmFmjCondition -Property $property -Condition Exist
        New-FsrmFmjCondition `
            -Property File.DateLastModified `
            -Condition LessThan `
            -Value 'Date.Now' `
            -DateOffset -365
    )

    New-FsrmFileManagementJob `
        -Name $name `
        -Namespace $namespace `
        -Condition $condition `
        -Action $action `
        -ReportFormat DHtml `
        -ReportLog Information, Error `
        -Schedule $schedule
    ````

## References

[Create a File Management Task](https://learn.microsoft.com/en-us/windows-server/storage/fsrm/create-file-management-task)

[New-FsrmFileManagementJob](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/new-fsrmfilemanagementjob)
