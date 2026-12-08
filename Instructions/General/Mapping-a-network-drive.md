# Mapping a network drive

## Desktop experience

1. Open **File Explorer**.
1. In File Explorer, click **This PC**.
1. In the toolbar, click the three dots and click **Map network drive**.
1. In Map Network Drive, in **Drive**, select the drive letter. In **Folder**, type the UNC path, for example **\\\\\<Server name\>\\\<Share name\>**.
1. Click **Finish**.

    To remove the mapping, in the context menu of the network drive, click **Disconnect**.

## PowerShell

1. Open **Terminal**.
1. Map the network drive.

    ````powershell
    $name = '' # Between the quotes insert the drive letter without colon, e.g. U
    $root = '' # Between the quotes insert the UNC path, e.g. \\VN1-SRV10\Users\User1

    New-PSDrive -Name $name -PSProvider FileSystem -Root $root -Persist
    ````

1. To remove the mapping, execute the following command.

    ````powershell
    Remove-PSDrive -Name $name
    ````

## References

[New-PSDrive](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-psdrive)
