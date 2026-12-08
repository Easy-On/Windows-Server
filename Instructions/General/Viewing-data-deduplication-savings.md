# Viewing data deduplication savings

## Desktop experience

1. Open **Server Manager**.
1. In Server Manager, click **File and Storage Services**, **Disks**.
1. In Disks, under **DISKS**, click the disk that contains the volume.
1. Under **VOLUMES**, in the context menu of the volume, click **Properties**.
1. In the volume properties, read the values beside **Deduplication rate** and **Deduplication savings**.

## Windows Admin Center

1. Navigate to **Windows Admin Center**.
1. In Windows Admin Center, click the file server.
1. In the server page, under **Tools**, click **Volumes**.
1. On the tab Inventory, click the volume.
1. In the pane Volume details, read the saved space under Deduplication and compression.

## PowerShell

1. Open **Terminal**.
1. Retrieve the deduplication status of the volume.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the file server

    Invoke-Command -ComputerName $computerName -ScriptBlock {
        Get-DedupStatus |
        Select-Object Volume, SavedSpace, OptimizedFilesCount, SavingsRate
    }
    ````

## References

[Monitor and report for Data Deduplication](https://learn.microsoft.com/en-us/windows-server/storage/data-deduplication/monitor-report)
