# Scheduling a storage report task

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, in the left pane, click **Storage Reports Management**.
1. In the context menu of **Storage Reports Management**, click **Schedule a New Report Task...**
1. In Storage Reports Task Properties, in **Report name**, type the name of the task.
1. Under **Report data**, activate the checkboxes of the reports to include.
1. For reports with parameters, such as **Files by Property**, click **Edit Parameters...**, select the parameters, and click **OK**.
1. Click the tab **Scope** and activate the checkboxes of the folder usage values to include.
1. Click the tab **Schedule**.
1. On the tab Schedule, in **Run at**, type the time and activate the checkboxes of the days.
1. To limit the run time, activate **Limit (in hours)** and type the hours.
1. Click **OK**.
1. To run the task immediately, in the context menu of the task, click **Run Report Task Now...**, and in Generate Storage Reports, click **OK**.
1. Wait until **Last Result** of the task equals **Success**.

## PowerShell

1. Open **Terminal**.
1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. Create the schedule and the report task.

    ````powershell
    $name = '' # Between the quotes insert the name of the task
    $day = 'Monday' # Day of the week
    $time = '07:00:00' # Start time
    $namespace = @() # Between the parentheses insert the quoted folder usage scopes, e.g. '[FolderUsage_MS=Group Files]'
    $reportType = @() # Between the parentheses insert the report types, e.g. LargeFiles, QuotaUsage

    $schedule = New-FsrmScheduledTask -Weekly $day -Time $time
    New-FsrmStorageReport `
        -Name $name `
        -Namespace $namespace `
        -Schedule $schedule `
        -ReportFormat DHtml `
        -ReportType $reportType
    ````

    *Note:* For the report type **FilesByProperty**, add the parameter **-PropertyName**.

1. Start the report task and confirm with **y**.

    ````powershell
    Start-FsrmStorageReport -Name $name
    ````

1. Retrieve the status until it changes from **Queued** to **NotRunning**.

    ````powershell
    Get-FsrmStorageReport -Name $name
    ````

## References

[Schedule a Set of Reports](https://learn.microsoft.com/en-us/windows-server/storage/fsrm/schedule-a-set-of-reports)

[New-FsrmStorageReport](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/new-fsrmstoragereport)
