# Configuring data deduplication

## Desktop experience

1. Open **Server Manager**.
1. If necessary, add the file server to Server Manager.

    [Adding servers to Server Manager](./Adding-servers-to-Server-Manager.md)

1. In Server Manager, click **File and Storage Services**, **Disks**.
1. In Disks, under **DISKS**, click the disk that contains the volume.
1. Under **VOLUMES**, in the context menu of the volume, click **Configure Data Deduplication...**
1. In \<Volume\> Deduplication Settings, beside **Data deduplication**, select the usage type.
1. Beside **Deduplicate files older than (in days)**, type the minimum file age and click **OK**.

    *Note:* Before clicking **OK**, you can click **Set Deduplication Schedule...** to examine and change the schedule.

## Windows Admin Center

1. Navigate to **Windows Admin Center**.
1. If necessary, add the file server to Windows Admin Center.

    [Adding servers to Windows Admin Center](./Adding-servers-to-Windows-Admin-Center.md)

1. In Windows Admin Center, click the file server.
1. In the server page, under **Tools**, click **Volumes**.
1. On the tab Inventory, click the volume.
1. In the pane Volume details, click **Settings**.
1. Under Deduplication and compression, activate **Enable deduplication**.
1. Select the usage type, type the minimum file age in days, and click **Save**.

## PowerShell

1. Open **Terminal**.
1. Enable deduplication on the volume and set the minimum file age.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the file server
    $volume = '' # Between the quotes insert the drive letter of the volume, e.g. D:
    $usageType = 'Default' # Default, HyperV, or Backup
    $minimumFileAgeDays = 3 # Insert the minimum file age in days

    Invoke-Command -ComputerName $computerName -ScriptBlock {
        Enable-DedupVolume -Volume $using:volume -UsageType $using:usageType
        Set-DedupVolume `
            -Volume $using:volume `
            -MinimumFileAgeDays $using:minimumFileAgeDays
    }
    ````

1. Review the deduplication settings and schedules.

    ````powershell
    Invoke-Command -ComputerName $computerName -ScriptBlock {
        Get-DedupVolume
        Get-DedupSchedule
    }
    ````

## References

[Install and enable Data Deduplication](https://learn.microsoft.com/en-us/windows-server/storage/data-deduplication/install-enable)

[Enable-DedupVolume](https://learn.microsoft.com/en-us/powershell/module/deduplication/enable-dedupvolume)
