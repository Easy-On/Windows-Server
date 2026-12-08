# Running a data deduplication job

## Desktop experience

1. Open **Task Scheduler**.
1. In Task Scheduler, in the context menu of **Task Scheduler (Local)**, click **Connect to Another Computer...**
1. In Select Computer, in **Another computer**, type the name of the file server and click **OK**.
1. In Task Scheduler, expand **Task Scheduler Library**, **Microsoft**, **Windows**, and click **Deduplication**.
1. In Deduplication, in the context menu of the job, click **Run**.

    The job **BackgroundOptimization** runs the optimization.

1. In the pane Actions, click **Refresh** until **Status** changes from **Running** to **Ready**.

## PowerShell

1. Open **Terminal**.
1. Start the job and wait for it to finish.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the file server
    $volume = '' # Between the quotes insert the drive letter of the volume, e.g. D:
    $type = 'Optimization' # Optimization, GarbageCollection, Scrubbing, or Unoptimization

    Invoke-Command -ComputerName $computerName -ScriptBlock {
        Start-DedupJob -Volume $using:volume -Type $using:type -Wait
    }
    ````

    *Note:* Without the parameter **-Wait**, the command returns immediately. In this case, execute **Get-DedupJob** until **State** is **Completed**.

## References

[Running Data Deduplication](https://learn.microsoft.com/en-us/windows-server/storage/data-deduplication/run)

[Start-DedupJob](https://learn.microsoft.com/en-us/powershell/module/deduplication/start-dedupjob)
