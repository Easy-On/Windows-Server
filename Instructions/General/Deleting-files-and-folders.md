# Deleting files and folders

## Desktop experience

1. Open **File Explorer**.
1. In File Explorer, navigate to the folder, for example **\\\\\<Server name\>\\\<Share name\>**.
1. Press CTRL+A to select all files and folders and press DELETE.
1. If a confirmation appears, click **Yes**.

## PowerShell

1. Open **Terminal**.
1. Delete the content of the folder.

    ````powershell
    $path = '' # Between the quotes insert the UNC path of the folder
    Get-ChildItem -Path $path -Force | Remove-Item -Recurse -Force
    ````

## References

[Remove-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/remove-item)
