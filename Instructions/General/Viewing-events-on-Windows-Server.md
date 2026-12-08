# Viewing events on Windows Server

## Desktop experience

1. Open **Event Viewer**.
1. In Event Viewer, in the context menu of **Event Viewer (Local)**, click **Connect to Another Computer...**
1. In Select Computer, click **Another computer**, type the name of the server, and click **OK**.
1. Expand **Windows Logs** and click the log, for example **Security**.
1. In the context menu of the log, click **Filter Current Log...**
1. In Filter Current Log, in **\<All Event IDs\>**, type the event IDs separated by commas and click **OK**.
1. Click an event to view its details.

## Windows Admin Center

1. Navigate to **Windows Admin Center**.
1. If necessary, add the server to Windows Admin Center.

    [Adding servers to Windows Admin Center](./Adding-servers-to-Windows-Admin-Center.md)

1. In Windows Admin Center, click the server.
1. In the server page, under **Tools**, click **Events**.
1. In Events, under **Windows Logs**, click the log, for example **Security**.
1. In the toolbar, click the icon *Filter*, select the filter criteria, and click **Apply**.
1. Click an event to view its description and details.

## PowerShell

1. Open **Terminal**.
1. Retrieve the events.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the server
    $logName = 'Security' # Name of the event log
    $id = @() # Between the parentheses insert the event IDs separated by commas

    $events = Get-WinEvent `
        -ComputerName $computerName `
        -FilterHashtable @{ LogName = $logName; Id = $id } `
        -MaxEvents 20
    ````

1. View the details of the events.

    ````powershell
    $events | Format-List
    ````

## References

[Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent)
