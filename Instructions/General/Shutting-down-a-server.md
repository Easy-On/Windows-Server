# Shutting down a server

## Desktop experience

1. Sign in to the server.
1. In the context menu of **Start**, click **Shut down or sign out**, **Shut down**.

## PowerShell

1. Open **Terminal**.
1. Shut down the server.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the server
    Stop-Computer -ComputerName $computerName -Force
    ````

## References

[Stop-Computer](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/stop-computer)
