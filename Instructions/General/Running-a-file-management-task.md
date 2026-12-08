# Running a file management task

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, in the left pane, click **File Management Tasks**.
1. In the context menu of the task, click **Run File Management Task Now...**
1. In Run File Management Task, ensure **Run the task in the background (recommended)** is selected and click **OK**.
1. Wait until the column **Last Run Time** changes to the current date and time.

## PowerShell

1. Open **Terminal**.
1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. Start the file management task.

    ````powershell
    $name = '' # Between the quotes insert the name of the task
    Start-FsrmFileManagementJob -Name $name -Confirm:$false
    ````

1. Retrieve the status of the task.

    ````powershell
    Get-FsrmFileManagementJob -Name $name | Select-Object Name, LastRun, LastError
    ````

    Repeat this step until **LastRun** changes to the current date and time.

## References

[Start-FsrmFileManagementJob](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/start-fsrmfilemanagementjob)
